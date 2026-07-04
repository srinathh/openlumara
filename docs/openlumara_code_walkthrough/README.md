# OpenLumara Code Walkthrough

This is a guided tour of the OpenLumara codebase, written for someone who has
never opened the repo before and wants to understand how it actually works —
not just what each file is for, but how a message travels from your keyboard
to the AI and back, and why the code is structured the way it is.

It's meant to be read **in order**, front to back, like a story. Each chapter
builds on the previous one and points at real files and real line numbers so
you can follow along in your editor.

## How this differs from the other docs in `docs/`

- **`openlumara_dev_docs/`** is *reference* documentation: one page per file,
  describing its public API, responsibilities, and key methods. Use it once
  you already understand the shape of the system and want to look something
  up ("what does `ToolcallManager.process()` do again?").
- **`openlumara_user_guide/`** is for end users running OpenLumara, not for
  people reading the source.
- **This walkthrough** is for developers who want to build a mental model of
  the whole system before diving into the reference docs. Each chapter links
  to the matching reference page(s) for when you want more detail than the
  narrative gives.

## Chapters

1. [Orientation](01_orientation.md) — the repo map, how the pieces fit
   together, and how to run the thing.
2. [Entry point & startup](02_entrypoint_and_startup.md) — `main.py` →
   `Manager.run()` → channels and modules coming to life.
3. [Channels](03_channels.md) — the `Channel` base class, and a full read of
   `channels/cli.py` as a worked example.
4. [Modules & tools](04_modules_and_tools.md) — the `Module` base class, how
   a plain Python method becomes a tool the AI can call, using
   `modules/calculator.py` as a worked example.
5. [Context, chat & storage](05_context_chat_storage.md) — how the "what do
   we actually send to the AI" prompt gets assembled, trimmed, and persisted.
6. [The full request lifecycle](06_request_lifecycle.md) — tracing one
   message end-to-end: user input → context build → AI call → tool-call loop
   → response, tying chapters 2-5 together.
7. [Config & commands](07_config_and_commands.md) — the schema-first config
   system, and the `/slash-command` layer that bypasses the AI entirely.
8. [Where to go next](08_where_to_next.md) — how to write your own module or
   channel, and a map of the reference docs for deeper dives.

## The one-paragraph mental model

OpenLumara is a single Python process (`main.py`) that starts a `Manager`
(`core/manager.py`). The `Manager` loads a set of **channels** (ways a human
talks to it — CLI, WebUI, Telegram, ...) and **modules** (plugins that add
tools, inject text into the system prompt, or run background tasks). Each
channel owns its own `Context`/`Chat` (conversation history) and drives the
same request loop: turn a user message into a full prompt, send it to an
OpenAI-compatible API via `APIClient`, and if the AI asks to call a tool,
hand that off to `ToolcallManager`, which executes it and loops the result
back to the AI until it's done. Everything is a plain async Python class;
there's no framework magic beyond `core.modules.load()`, which scans a
package's files for classes and instantiates the ones that are enabled.
