# 1. Orientation

## What OpenLumara is

OpenLumara (`main.py`, `README.md:1-45`) is a modular, token-efficient AI
agent framework: a long-running Python process that connects to any
OpenAI-compatible chat completions API (llama.cpp, koboldcpp, OpenAI, etc.)
and exposes it through one or more "channels" (CLI, WebUI, Telegram, Discord,
Matrix...). Its defining design choice is that **almost everything is a
plugin**. The system prompt, memory, scheduling, shell access, time-awareness
— all of it lives in `modules/` and can be switched off, right down to
running with an empty system prompt (`--pure` mode).

## Repo map

```
main.py                 # process entry point, CLI arg parsing
core/                   # the framework itself — never user-editable
  manager.py            #   Manager: boots everything, owns the main loop
  module.py             #   Module base class (what plugins subclass)
  channel.py            #   Channel base class (what UIs subclass)
  modules.py            #   dynamic class discovery + dependency auto-install
  context.py            #   builds/trims the prompt sent to the AI
  chat.py               #   persisted message history for one channel
  storage.py            #   StorageList/StorageDict/StorageText (auto-saving)
  config.py             #   schema-first config loading & synchronization
  commands.py           #   /slash-command dispatch
  api_client.py          #   thin wrapper around the OpenAI SDK
  toolcalls.py           #   executes tool calls and loops results back to the AI
  functions.py, exceptions.py  # small utilities
modules/                # built-in plugins (memory, scheduler, calculator, ...)
channels/               # built-in UIs (cli.py, webui.py, telegram.py, ...)
user_modules/           # your own plugins go here (gitignored, empty by default)
user_channels/          # your own channels go here
docs/                   # you are here
```

Everything under `core/` is infrastructure. Everything under `modules/` and
`channels/` is a "citizen" of that infrastructure — ordinary Python classes
that subclass `core.module.Module` or `core.channel.Channel` and get
auto-discovered. There's no plugin registry to edit by hand; dropping a file
into `modules/` and enabling it in `config.yml` is enough (see
[Entry point & startup](02_entrypoint_and_startup.md)).

## Running it

```
python main.py            # loads config.yml, starts all enabled channels
python main.py --cli       # force CLI-only mode, ignoring configured channels
python main.py --pure      # disable all modules — talk to the bare model
python main.py --coder     # enable only the `coder` module (coding-agent mode)
```

These flags are parsed in `main_loop()` (`main.py:20`) and handed to
`core.manager.Manager(cmdline_args=args)` (`main.py:78`).

## Configuration at a glance

`config.yml` (created on first run from the schema in `core/config.py`)
has four top-level sections that recur throughout the codebase:

```yaml
core:      { data_folder, cmd_prefix, tool_timeout, ... }
api:       { url, key, max_context, max_messages, ... }
model:     { name, temperature, use_tools, ... }
channels:  { enabled: [...], disabled: [...], settings: { <channel>: {...} } }
modules:   { enabled: [...], disabled: [...], settings: { <module>: {...} } }
```

`user_channels` / `user_modules` mirror `channels` / `modules` but point at
the `user_channels/` and `user_modules/` folders instead of the built-in
ones. This is covered in depth in
[Config & commands](07_config_and_commands.md); for now just know that
"enabled" lists of names are what `Manager` uses to decide what to load.

## A note on naming

Class names are automatically translated to snake_case for use as config
keys, tool-name prefixes, and log categories. `core.modules.get_name()`
(`core/modules.py:300-312`) does this: `Calculator` → `calculator`,
`TokenThreshold` → `token_threshold`. Every module/channel author relies on
this — you never register a name yourself, it's derived from the class.

Next: [2. Entry point & startup](02_entrypoint_and_startup.md).
