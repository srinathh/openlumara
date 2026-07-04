# 3. Channels

A channel is "how a human talks to OpenLumara." Every channel — CLI, WebUI,
Telegram, Discord, Matrix, the API bridge — subclasses `core.channel.Channel`
(`core/channel.py:21`) and implements a `run()` coroutine that's however that
UI wants to get input (reading stdin, polling Telegram's long-poll API,
running a web server, ...). Everything else — sending to the AI, running
`/commands`, tracking conversation history, streaming tokens — is inherited
for free.

## What `Channel.__init__` sets up

```python
# core/channel.py:32-62 (abridged)
def __init__(self, manager, is_user_channel=False):
    self.manager = manager
    self.name = core.modules.get_name(self)
    self.commands = core.commands.Commands(self)
    self.context = core.context.Context(self)      # this channel's own conversation
    self.tc_manager = core.toolcalls.ToolcallManager(self)
    self.agentic_loop_start: int = -1
    self.config = core.config.ConfigManager(core.config.config, [...])
    self.push_queue = asyncio.Queue()
```

The key thing to internalize: **each channel has its own `Context`
(and therefore its own `Chat` history)**. Your CLI session and your Telegram
session are two entirely separate conversations with independent token
budgets — they don't share history, only the same set of loaded modules and
the same AI connection. Whichever channel most recently sent a message
becomes `manager.channel`, the "currently active" one used e.g. for
system-prompt personalization (`_set_as_active_channel()`,
`core/channel.py:85-94`).

`__init_subclass__` (`core/channel.py:64-72`) merges each subclass's
`settings` dict with its parent's, so a base channel class can declare
settings that all its subclasses inherit (used by, e.g., channels that share
a common HTTP-transport base).

## The two ways to talk to the AI: `send()` and `send_stream()`

Every channel's `run()` loop eventually calls one of these two methods with
a user message dict (`{"role": "user", "content": "..."}`). They do the same
job — command check → auto-reconnect → append to history → module hooks →
build context → call the API → handle tool calls → append the response —
but `send()` returns a single finished message and `send_stream()` is an
async generator yielding typed tokens (`{"type": "content", ...}`,
`{"type": "tool_call_delta", ...}`, etc.) as they arrive, for UIs that can
render partial output.

We trace this in full, with both branches, in
[6. The full request lifecycle](06_request_lifecycle.md). For now, the
shape to notice in `send()` (`core/channel.py:233-347`):

```python
# is it a /command? handle it and return early — commands never reach the AI
if is_cmd and message.get("role", "user") == "user":
    cmd_response = await self.commands.process_input(message, authorized=commands_authorized)
    ...

# lazily (re)connect
if not self.manager.API.connected:
    reconnected = await self.manager.API.connect()

await self.context.chat.add(message)          # persist the user's message
# ... run every module's on_user_message() hook ...
context = await self.context.get(system_prompt=True, end_prompt=True)
response = await self.manager.API.send(context)
# ... if response has tool_calls, hand off to self.tc_manager.process() ...
```

## Worked example: `channels/cli.py`

`Cli` (`channels/cli.py:14`) is the smallest complete channel and worth
reading start to finish — everything else is a variation on it.

- `dependencies = ["prompt_toolkit"]` (`channels/cli.py:17`) — this is the
  exact mechanism from [chapter 2](02_entrypoint_and_startup.md#how-discovery-actually-works-coremodulesload)
  that gets `prompt_toolkit` auto-installed the first time you enable `cli`.
- `settings = {"show_reasoning": {...}}` (`channels/cli.py:21-26`) declares a
  user-configurable option that shows up under `channels.settings.cli` in
  `config.yml` automatically (config schema generation is covered in
  [chapter 7](07_config_and_commands.md)).
- `run()` (`channels/cli.py:88-122`) is a `prompt_toolkit` input loop. Note
  the early bail-out: `if not sys.stdin.isatty(): return False` — the CLI
  channel deliberately turns itself off if it's not attached to a real
  terminal (e.g. running as a background service), which is how
  `README.md` can say it "auto-disables itself when ran as a background
  server."
- `_process_message()` (`channels/cli.py:61-86`) is where it actually talks
  to the AI, and it does so through a *helper the base class provides*
  rather than hand-rolling stream handling:

  ```python
  # channels/cli.py:70-73
  async for token in self.format_stream_for_text(
      self.send_stream({"role": "user", "content": msg}, commands_authorized=True),
      use_markdown=False
  ):
  ```

  `format_stream_for_text()` (`core/channel.py:602-736`) is a base-class
  utility that consumes the raw token stream from `send_stream()` and
  turns it into nicely formatted text — adding "**Thinking**" /
  "**Conclusion**" headers around reasoning content, rendering tool calls as
  readable strings, collapsing repeated newlines — so that a plain
  text-based channel doesn't have to reimplement that logic. Compare this
  to how `channels/webui.py` instead consumes `send_stream()`'s raw tokens
  directly to drive its richer UI (message bubbles, live tool-call
  rendering) — same underlying stream, different presentation.
- `on_push()` (`channels/cli.py:124-126`) and `on_log()`
  (`channels/cli.py:128-138`) are the two ways *other* parts of the system
  talk back to a channel unprompted: `on_push` for AI-initiated messages
  (reminders from the scheduler module, notifications), `on_log` for the
  framework's logging broadcast (see `Manager.log()`,
  `core/manager.py:42-45`, which calls `channel.on_log()` on *every* loaded
  channel).
- `on_shutdown()` (`channels/cli.py:140-142`) just flips `self.running =
  False` so the `while self.running` loop in `run()` exits cleanly.

## Push messages: talking to the user without them talking first

`push()` (`core/channel.py:759-775`) is how a module (say, the scheduler
firing a reminder) gets a message in front of the user proactively. It adds
the message to chat history and puts it on `self.push_queue`, an
`asyncio.Queue`. `_push_consumer()` (`core/channel.py:167-180`) — started as
its own task per channel in `Manager.run()` (`core/manager.py:252`) —
drains that queue one message at a time and calls the channel's `on_push()`
override. Routing through a queue (instead of calling `on_push()` directly)
means a burst of scheduled reminders gets delivered in order and doesn't
race with whatever the channel's `run()` loop is doing.

## The channel-authoring contract

`README.md:61-116` shows the minimal shape of a custom channel, and it maps
directly onto what we just covered: subclass `core.channel.Channel`,
implement `run()` using `self.send()`/`self.send_stream()`, optionally
implement `on_push()`. That's the entire interface contract; there is no
abstract base method you're required to override besides `run()`
(`core/channel.py:738-740` is just a `pass` stub).

Next: [4. Modules & tools](04_modules_and_tools.md).
