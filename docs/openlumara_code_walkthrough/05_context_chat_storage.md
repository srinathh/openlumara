# 5. Context, chat & storage

This chapter covers the three classes responsible for "what does the AI
actually see," and "where does any of this live on disk." Every channel owns
one `Context` (`core/context.py`), which owns one `Chat`
(`core/chat.py`), and `Chat` (like most persisted data in OpenLumara) is
backed by the generic storage classes in `core/storage.py`.

## `core.storage`: the persistence primitives

Three classes, each a subclass of a builtin Python container that saves
itself to disk:

- **`StorageList(name, type)`** — subclasses `list`. Used for chat histories,
  the scheduler's job queue, etc.
- **`StorageDict(name, type)`** — subclasses `dict`. Used for config, save
  data, module state.
- **`StorageText(name)`** — a single string in a text file.

`StorageList.__init__` (`core/storage.py:11-55`) resolves a safe on-disk
path via `core.sandbox_path()` (path-traversal protected — see
`core/functions.py`), picks a file extension based on the `type` argument
(`"json"`→`.json`, `"yaml"`→`.yml`, `"msgpack"`→`.mp`, `"text"`→`.txt`), and
either loads an existing file or creates one. `save()`
(`core/storage.py:96-113`) serializes with the matching library (`json`,
`yaml`, `msgpack`) and is a no-op when `core.storage.TEMPORARY` is set — this
is what backs `--tmp` mode (`main.py:66-69`): the storage classes keep
working entirely in memory, they just never touch disk.

`msgpack` shows up specifically for `save.msgpack` (the manager's small
save-state dict) and for structured data like the scheduler's job list — a
compact binary format that's fast to load on every startup without a full
JSON parse.

Every other persisted structure in OpenLumara (chat history, memories, the
scheduler's jobs, character definitions) is one of these three classes with
a specific `name`/`type`. If you're writing a module that needs to persist
something, this is almost always the right building block rather than
hand-rolling file I/O.

## `core.Chat`: one conversation's message history

`Chat` (`core/chat.py:8`) wraps a `StorageList` of *chat sessions* — plural,
because a channel can have many named/dated chats, only one of which is
"current" at a time (`self.current`, an index into `self.data`).

Worth knowing about `Chat.__init__` (`core/chat.py:18-52`):

- **Startup cleanup.** It walks every stored chat backwards and deletes any
  that are empty, or "command-only" — i.e. every message is a `/command`
  and its response (`_is_command_only()`, `core/chat.py:54-78`). This keeps
  the chat list from filling up with junk sessions where someone only ran
  `/status` and never actually talked to the AI.
- **Auto-resume.** If `core.auto_resume_chats` is on, it reads a tiny
  sidecar file (`<channel>_current_chat`, just the integer index) to restore
  which chat was active last time (`core/chat.py:44-52`). This is per
  channel, since each channel has its own `Chat` instance.

### Adding a message: `Chat.add()`

```python
# core/chat.py:342-382 (abridged)
async def add(self, message: dict, ghost=False):
    if self.current is None:
        await self.new()

    new_message = message.copy()
    if not self.data[self.current]["title"].strip():
        # auto-title from the first message's content
        ...

    if ghost:
        new_message["ghost"] = True

    # let every module inject something into this message (e.g. timestamps)
    injections = [await module.on_message_inject() for module in self.channel.manager.modules.values() ...]
    if injections:
        new_message["injection"] = "\n\n".join(injections)

    self.data[self.current]["messages"].append(new_message)
    await self.save()
```

Two flags on a message are worth remembering because they're checked later
in `Context.get()`:

- **`ghost=True`** — the message is stored (so a human looking at chat
  history sees it) but is invisible to the AI. Used for things like
  system-generated notes that shouldn't count as "the AI said this."
- **`injection`** — text queued up from every module's `on_message_inject()`
  hook (e.g. a timestamp module). It's stored *alongside* the message but
  only merged into the actual content when the context is built for the API
  (`core/context.py:149-157`) — this keeps the raw stored message clean for
  display purposes while still permanently baking the injected info into
  what the AI eventually sees for that turn.

`Chat` also tracks token usage per chat (`get_token_usage()` /
`set_token_usage()`, `core/chat.py:398-411`) and can estimate tokens locally
with `tiktoken` when the API doesn't report usage
(`count_tokens()`, `core/chat.py:428-507`) — it prefers whatever the API
reports (`using_api_token_data`) and only falls back to local counting
otherwise.

## `core.Context`: assembling what actually gets sent

`Context.get()` (`core/context.py:15-205`) is the single most
consequential method in the framework — it's what turns "a pile of stored
messages plus some module hooks" into the exact `messages` array sent to the
chat completions API. Reading it as a pipeline:

1. **Bail out if disconnected** (`core/context.py:26-27`) — no point
   building a prompt with nowhere to send it.
2. **System prompt.** If requested, calls
   `manager.get_system_prompt()` (covered in
   [chapter 4](04_modules_and_tools.md#modules-with-settings-and-background-tasks))
   and wraps it as a `{"role": "system"|"developer", "content": ...}`
   message. The role name itself is conditional:
   `system_role = "system" if not supports_developer_role else "developer"`
   (`core/context.py:32`) — some APIs use OpenAI's newer `"developer"` role
   instead of `"system"`.
3. **History**, several passes over `chat.get()`'s raw list, in this order:
   - **Summarization cutoff.** If a special `SUMMARIZATION_CUTOFF` signal
     message exists anywhere in history, everything before it is dropped and
     replaced with a synthetic `"Summarize our chat so far."` prompt
     (`core/context.py:57-61`) — this is how chat summarization can compact
     old history without actually deleting it from the stored log a human
     might scroll back through.
   - **Strip ghost/signal messages** (`core/context.py:64`) and **invalid
     assistant messages** — ones with neither content nor tool calls
     (`core/context.py:66-70`).
   - **Reasoning stripping**, controlled by two config flags:
     `model.keep_reasoning_in_context` (strip `reasoning_content` from
     *everything* if off, `core/context.py:73-74`) and
     `model.only_preserve_reasoning_for_current_agentic_loop` (strip
     reasoning from tool-call messages *before* `channel.agentic_loop_start`,
     `core/context.py:76-87`) — this is a token-saving measure: reasoning
     from three tool calls ago in a finished agentic turn is rarely useful
     to keep resending.
   - **`max_messages` cap** (`core/context.py:89-91`, default 200) — a hard
     ceiling applied before token-based trimming even runs.
   - **Multimodal stripping** — every message except the *last* one has any
     non-text content parts (images, etc.) removed, replaced with
     `"[multimedia content]"` if nothing textual remains
     (`core/context.py:93-116`). Only the most recent multimodal message is
     worth the tokens; older ones are summarized away.
   - **Turn-order enforcement** — inserts a spacer `{"role": "user"/"assistant",
     "content": " "}` message wherever two same-role messages would appear
     back to back, *except* assistant→tool→assistant, which is the valid
     tool-use pattern (`core/context.py:118-140`). Many chat APIs are picky
     about strict `system → user → assistant → user → ...` alternation, and
     this is the safety net that guarantees it regardless of what the stored
     history actually looks like.
4. **End prompt.** Same idea as the system prompt but appended after
   history (`manager.get_end_prompt()`), used for fast-changing content like
   the current time — putting it at the end instead of interleaved with
   history means older cached prompt tokens don't get invalidated just
   because the clock ticked.
5. **Injection merging** — the `injection` field queued up by `Chat.add()`
   gets appended into each user message's content here, right before
   sending (`core/context.py:149-157`), then deleted from the dict.
6. **Token-budget trimming.** Combines system + history + end prompt and
   counts tokens (`chat.count_tokens()`). If over `max_tokens * 0.95` (a 5%
   safety buffer, `core/context.py:167`), it **binary-searches** for the
   minimum prefix of history messages to drop
   (`core/context.py:172-191`) rather than linearly popping messages one at
   a time — meaningful when history is long and each `count_tokens()` call
   isn't free.
7. **Final overflow guard.** If even an empty history still overflows
   (meaning the system prompt + end prompt alone are too big), it pushes a
   warning to the channel and **disconnects the API** rather than silently
   sending an oversized, likely-to-error request
   (`core/context.py:195-203`).

The result is a plain list of OpenAI-style message dicts — exactly what
`APIClient.send()`/`send_stream()` expect (see
[chapter 6](06_request_lifecycle.md)).

## Why `Context` and `Chat` are split at all

It would be simpler to have one class do both storage and prompt-building.
They're separate because *frontend channels need the raw, untransformed
history* (what a human should see scrolling through a chat — including
ghost messages if a UI chooses to reveal them, without the turn-order
spacers or multimodal stripping) while *the API needs the transformed,
budget-fitted version*. `Context.get()` is deliberately the only place those
transformations happen; `Chat.get()` always returns the untouched stored
list.

Next: [6. The full request lifecycle](06_request_lifecycle.md), where all of
this gets tied together end to end.
