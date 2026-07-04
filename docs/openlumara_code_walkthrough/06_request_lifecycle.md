# 6. The full request lifecycle

This chapter traces one message end to end, tying together every class from
chapters 2-5. We'll follow the streaming path (`Channel.send_stream()`),
since it's the one real UIs use, noting where the non-streaming `send()`
differs.

## Step 0: a human types something

A channel's `run()` loop (e.g. `channels/cli.py:88-122`) gets a line of
input and calls:

```python
async for token in self.send_stream({"role": "user", "content": msg}, commands_authorized=True):
    ...
```

Everything from here on happens inside `core/channel.py`,
`core/context.py`, `core/api_client.py`, and `core/toolcalls.py`.

## Step 1: is it a command?

`send_stream()` (`core/channel.py:349-512`) first sets itself as the active
channel (`_set_as_active_channel()`), then checks whether the message starts
with the configured command prefix (`/` by default,
`core.cmd_prefix`). If so, it's routed to `self.commands.process_input()`
(`core/commands.py` — see [chapter 7](07_config_and_commands.md)) and the
function returns *without ever touching the AI*. This is the "bypasses the
AI completely" behavior `README.md:44` describes for things like
`/restart`.

## Step 2: reconnect if needed

```python
# core/channel.py:378-383
if not self.manager.API.connected:
    reconnected = await self.manager.API.connect()
    if not reconnected:
        yield {"type": "content", "content": self._get_disconnection_message()}
        return
```

One silent reconnect attempt. If it fails, the user gets a friendly message
built from `APIClient.get_connection_status()`
(`core/channel.py:96-110`) rather than a raw exception — pointing them at
missing config, not a stack trace.

## Step 3: persist the user's message and estimate tokens

`await self.context.chat.add(user_message)` (`core/channel.py:386-388`) —
this is the `Chat.add()` call from [chapter 5](05_context_chat_storage.md),
which also runs every module's `on_message_inject()` hook. Then a token
estimate is computed and yielded immediately as a `token_usage` token
(`core/channel.py:390-409`) so a UI's token bar can update *before* the AI
has even responded.

## Step 4: run `on_user_message()` hooks

```python
# core/channel.py:412-428
for module_name, module in self.manager.modules.items():
    if hasattr(module, "on_user_message"):
        usr_msg_result = await module.on_user_message(message.get("content", ""))
        if usr_msg_result is False:
            return
```

Any module can veto the AI's response entirely by returning `False` here —
the generator just ends, having already stored the user's message but never
calling the AI. (No built-in module currently does this, but it's the
sanctioned interception point for a module that wants to "handle" certain
messages itself.)

## Step 5: build the context

```python
# core/channel.py:431
context = await self.context.get(system_prompt=True, end_prompt=True)
```

This is the entire pipeline from [chapter 5](05_context_chat_storage.md#core-context-assembling-what-actually-gets-sent):
system prompt assembly, history transforms, token trimming, turn-order
enforcement. `context` is now a plain list of message dicts ready for the
API.

## Step 6: call the AI

```python
# core/channel.py:440
async for token in self.manager.API.send_stream(context):
    yield token
    ...
```

`APIClient.send_stream()` (`core/api_client.py:364-393`) calls the internal
`_request()` (`core/api_client.py:179-340`), which builds the actual OpenAI
SDK request dict — model name, `messages`, `tools` (from
`manager.tools`, see [chapter 4](04_modules_and_tools.md)), temperature,
`max_completion_tokens`, reasoning-effort, any `api.custom_fields` the user
configured — and wraps the SDK call in an `asyncio.Task` so it can be
cancelled mid-flight if `self.cancel_request` is set (used by `/stop`,
`core/api_client.py:280-289`).

The raw SDK stream is decoded token-by-token by `_recv_stream()`
(`core/api_client.py:440-591`) into a small set of typed dicts:

| `type` | Meaning |
|---|---|
| `content` | a chunk of normal assistant text |
| `reasoning` | a chunk of the model's reasoning/thinking trace |
| `tool_call_delta` | a partial tool-call argument being streamed in |
| `tool_calls` | the complete, accumulated set of tool calls once the model finishes requesting them |
| `token_usage` | prompt/completion token counts, when the API reports them |
| `prompt_progress` / `timings` | optional server-side generation stats |

Back in `Channel.send_stream()`, most of these are just accumulated
(`final_content.append(...)`, `core/channel.py:453-457`) and re-yielded
straight to the caller — the channel doesn't need to understand tool calls
itself, because as soon as a `tool_calls` token shows up, it hands off to
`ToolcallManager`:

```python
# core/channel.py:461-468
elif token_type == "tool_calls":
    tool_calls_occurred = True
    toolcall_request = await self.tc_manager._build_recursive_request(token, final_content, final_reasoning)
    async for sub_token in self.tc_manager.process(toolcall_request):
        yield sub_token
```

## Step 7: the tool-call loop, in `ToolcallManager.process()`

This is the recursive heart of "agentic" behavior
(`core/toolcalls.py:99-306`). Given an assistant message that contains tool
calls, it:

1. **Repairs malformed JSON** in each tool call's arguments using
   `json_repair` (`_repair_tool_calls()`, `core/toolcalls.py:47-72`) —
   models frequently emit near-valid JSON (trailing commas, unescaped
   quotes); this papers over that before anything downstream has to care.
2. **Adds the assistant's tool-call message to chat history**
   (`core/toolcalls.py:119`) and, if `push=True` (only true for the
   non-streaming `send()` path, which pushes it as a display update),
   pushes it to the channel.
3. **For each tool call**, resolves which module owns it by prefix-matching
   the tool name against every loaded module's namespaced prefix
   (`f"{module_name}_"`, `core/toolcalls.py:138-150`) — this is the exact
   reverse of the naming scheme set up in
   [`Manager.load_module_tools()`](04_modules_and_tools.md#from-method-to-tool-managerload_module_tools),
   e.g. `calculator_calc` → module `calculator`, method `calc`.
4. **Checks it isn't disabled** (`tool_name not in manager.tool_names` or
   `method_name in module_instance.disabled_tools`) and, if it is, feeds the
   AI a synthetic error tool-response instead of calling anything
   (`core/toolcalls.py:152-166`) — this is how a module can dynamically turn
   individual tools on/off (via `self.disabled_tools` in its own
   `__init__`/`on_ready`) without unloading the whole module.
5. **Calls the actual method** with a hard timeout
   (`core.tool_timeout`, default from `config.yml`, wrapped in
   `asyncio.wait_for()`, `core/toolcalls.py:179-183`). Both a timeout and any
   other exception get caught and turned into a `module.result(..., success=False)`
   dict rather than propagating and killing the whole chain
   (`core/toolcalls.py:188-195`) — one flaky tool never crashes the
   conversation.
6. **Wraps the result as a `{"role": "tool", "tool_call_id": ..., "content":
   ...}` message**, yields it immediately (so a UI can show "tool finished,
   here's the result" in real time), and appends it to chat history
   (`core/toolcalls.py:197-216`).
7. **Once every tool call in the batch has a result, sends everything back
   to the AI** — a fresh `send_stream()` call using the now-updated context
   (`core/toolcalls.py:238-241`).
8. **If the AI's follow-up response contains *more* tool calls**, `process()`
   calls **itself recursively** (`core/toolcalls.py:268-280`), yielding
   through every level so the top-level caller sees one continuous token
   stream regardless of how many tool-call rounds happen underneath. This is
   the actual "agentic loop": the AI can chain arbitrarily many tool calls —
   read a file, then search the web, then write a file — and the whole
   chain unwinds back through this same recursive generator.
9. **Only the innermost call** (the one that finally gets a response with no
   more tool calls) appends the final assistant message to chat history and
   sets `self.channel.agentic_loop_start = len(history) - 1`
   (`core/toolcalls.py:282-298`) — this index is what
   [`Context.get()`](05_context_chat_storage.md#core-context-assembling-what-actually-gets-sent)
   later uses to decide which reasoning content is "from the current
   agentic turn" versus stale reasoning from a finished one.

Cancellation (`/stop`, or the API client's `cancel_request` flag) is checked
at multiple points throughout this loop (`core/toolcalls.py:227-229`,
`:242-244`, `:277-279`) so a long tool-call chain can be aborted between
tool executions rather than only at the very start.

## Step 8: back in the channel, wrap up

Once `send_stream()`'s own loop finishes (either no tool calls occurred, or
the recursive chain above has fully unwound), it:

- yields a final `token_usage` estimate if the API never reported one
  (`core/channel.py:486-488`),
- if no tool calls happened at all, builds and stores the final assistant
  message itself (`core/channel.py:490-500`) — this is the "simple" path,
  a plain text reply with no tools involved,
- runs every module's `on_assistant_message()` hook
  (`core/channel.py:502-512`) — e.g. this is the hook the memory module uses
  to decide whether something in the reply is worth remembering.

## The non-streaming `send()` path, briefly

`send()` (`core/channel.py:233-347`) follows the identical shape but calls
`manager.API.send()` (non-streaming) instead of `send_stream()`, and passes
`push=True` into `tc_manager.process()` so intermediate tool-call messages
get pushed to the channel's `push_queue` for display as they happen, since
there's no token-by-token stream to observe them in otherwise. Everything
else — command check, reconnect, module hooks, context building, the same
recursive `ToolcallManager.process()` — is shared logic.

## Sequence diagram

```
User → Channel.send_stream()
         │
         ├─ is /command? → Commands.process_input() → done (AI never called)
         │
         ├─ Chat.add(user_message)         [core/chat.py]
         ├─ module.on_user_message() ×N
         ├─ Context.get()                  [core/context.py: builds prompt]
         │
         ├─ APIClient.send_stream(context) [core/api_client.py: talks to LLM]
         │      └─ yields content/reasoning/tool_calls/token_usage tokens
         │
         ├─ tool_calls token? → ToolcallManager.process()   [core/toolcalls.py]
         │      ├─ repair JSON, resolve module by name prefix
         │      ├─ execute tool method (timeout-guarded)
         │      ├─ Chat.add(tool result)
         │      ├─ APIClient.send_stream(updated context)   ── recurse if more tool_calls
         │      └─ Chat.add(final assistant message) [innermost call only]
         │
         └─ module.on_assistant_message() ×N
```

Next: [7. Config & commands](07_config_and_commands.md).
