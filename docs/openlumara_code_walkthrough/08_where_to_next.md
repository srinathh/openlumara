# 8. Where to go next

You now have the full loop in your head: `main.py` boots a `Manager`, which
discovers and loads channels and modules by scanning the filesystem
(chapter 2); each channel drives the same `send()`/`send_stream()` flow
against its own `Context`/`Chat` (chapters 3 and 5); modules add tools,
prompts, and background behavior with almost no boilerplate (chapter 4);
and one message's journey through context-building, the API, and the
recursive tool-call loop is the same regardless of which channel started it
(chapter 6). Config and commands (chapter 7) are the control plane that sits
beside all of it without ever touching the AI.

## Writing your own module

1. Create `user_modules/my_thing.py`:

   ```python
   import core

   class MyThing(core.module.Module):
       """One-line description shown in tool listings and /help."""

       settings = {
           "greeting": {"description": "What to say", "default": "hi"}
       }

       async def on_ready(self):
           self.log("my_thing", "ready")

       async def say_hello(self, name: str):
           """
           Say hello to someone.

           Args:
               name: who to greet
           """
           return self.result(f"{self.config.get('greeting')}, {name}!")
   ```

2. Add `my_thing` to `user_modules.enabled` in `config.yml` (or just ask the
   AI to enable it, if the `modules` module is on — `README.md:37`).
3. Restart (or, if you're editing config live, `/config` + reload handles
   most of this without a restart — see [chapter 7](07_config_and_commands.md#config-the-one-command-that-edits-the-schema-live)).

That's it — no manifest, no registration call. `core.modules.get_name()`
turns `MyThing` into `my_thing`; `load_module_tools()` turns `say_hello`
into tool `my_thing_say_hello`; `config.py`'s schema discovery picks up your
`settings` dict the first time it scans the file.

## Writing your own channel

Follow the exact template in `README.md:61-116`, subclassing
`core.channel.Channel` and implementing `run()`. Re-read
[chapter 3](03_channels.md) for what you get for free (`send()`,
`send_stream()`, `format_stream_for_text()`, the push queue) versus what you
have to build yourself (the actual I/O — reading stdin, a bot API, a web
socket).

## The reference docs, mapped to what you just read

Now that you have the narrative, these per-file reference pages under
`docs/openlumara_dev_docs/` are worth bookmarking for quick lookups:

- **Architecture overview**: [`openlumara_dev_docs/architecture.md`](../openlumara_dev_docs/architecture.md)
  — a denser, list-form version of everything in this walkthrough.
- **Core classes**, one page each in [`openlumara_dev_docs/core/`](../openlumara_dev_docs/core/):
  `manager.md`, `module.md`, `channel.md`, `context.md`, `chat.md`,
  `storage.md`, `config.md`, `commands.md`, `api_client.md`, `toolcalls.md`,
  `functions.md`, `exceptions.md`.
- **Channels**, one page each in [`openlumara_dev_docs/channels/`](../openlumara_dev_docs/channels/):
  `cli.md`, `webui.md`, `webui_frontend.md`, `discord.md`, `telegram.md`,
  `matrix.md`.
- **WebUI frontend internals** (the JS side of `channels/webui/`) are
  documented per-file in [`openlumara_dev_docs/webui_js_docs/`](../openlumara_dev_docs/webui_js_docs/)
  — out of scope for this walkthrough, which focuses on the Python backend.
- **End-user documentation** (not for developers) lives in
  [`openlumara_user_guide/`](../openlumara_user_guide/) — useful if you want
  to see a feature (memory, characters, the scheduler) from the user's point
  of view before reading the module that implements it.

## Modules worth reading next, in rough order of how much they teach you

- `modules/calculator.py` — already covered fully in
  [chapter 4](04_modules_and_tools.md); the simplest complete module.
- `modules/memory.py` — a module that uses `on_system_prompt()` for
  real (not just a hook description) to inject persisted state into every
  request.
- `modules/scheduler.py` — background tasks done "the hard way" (its own
  managed `asyncio.Task` instead of `on_background()`), plus a `"select"`-type
  setting.
- `modules/characters.py` — the module `Manager.get_system_prompt()` special-cases
  by name (`core/manager.py:493-506`) to suppress every other module's
  prompt when a character is active; a good example of a module reaching
  into framework-level behavior via config rather than a hook.
- `modules/sandboxed_shell.py` / `modules/unsafe_shell.py` — the `unsafe =
  True` flag in practice, and running tool code inside a container boundary.
- `channels/webui.py` — the biggest channel by far; read it *after* `cli.py`
  so the extra complexity (websockets, live tool-call rendering, settings
  UI backend) reads as "more of the same primitives," not new concepts.

## Contributing

See `CONTRIBUTING.md` at the repo root for the project's contribution
guidelines.
