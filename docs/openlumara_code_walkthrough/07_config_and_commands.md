# 7. Config & commands

Two systems glue the framework together but never touch the AI directly:
the config system decides what's loaded and how it behaves, and the command
system lets a human control OpenLumara by typing `/something` instead of
talking to the model.

## Config: schema-first, discovered without importing

The central problem `core/config.py` solves: **the config file needs to
contain settings for every module and channel that exists on disk — even
disabled ones — so that a setting isn't wiped out just because you toggled
something off.** But importing every module just to read its `settings`
dict would run arbitrary code and might fail on missing dependencies. The
solution is a two-tier discovery mechanism:

1. **Filesystem discovery, no imports.** `_discover_available_names()`
   (`core/config.py:174-181`) just calls `pkgutil.iter_modules()` on a
   package's `__path__` — this is how the config system knows `"telegram"`
   exists as a channel even if it's disabled and its dependencies aren't
   installed.
2. **On-disk schema cache, checksummed per file.** `_get_module_schema_cache()`
   (`core/config.py:273-380`) maintains `.module_cache.json`: for each
   module/channel file, it stores the flattened `settings` dict, docstring,
   `unsafe` flag, and an MD5 checksum of the source file
   (`_get_file_checksum()`). On every load, it re-checksums files on disk and
   only re-imports (via `core.modules.load(..., loading_config=True)`) the
   ones whose checksum changed, or that are new, or whose file disappeared.
   This is what lets `get_schema()` (`core/config.py:394-410`) return "every
   setting for every module that has ever existed on disk" cheaply, without
   re-importing forty files on every single config read.

`get_module_structure()` (`core/config.py:412-455`) is the same cache
reshaped into a lookup by module name with full metadata (`doc`, `unsafe`,
`type`) — this is what powers both `main.py`'s dynamic `--modules.settings.*`
CLI flags (`main.py:52`) and the `/config` command's ability to show you a
module's settings with descriptions (`core/commands.py:190-225`).

### The load pipeline: `core.config.load()`

`load()` (`core/config.py:563-626`), called once at startup
(`main.py:32`) and again whenever dependency installation changes the
module set (`core/manager.py:71`, `:102`), does, in order:

1. Read `config.yml` into a `StorageDict` (`core/config.py:580`) — if it
   doesn't exist yet, `new_config = True` and defaults (`DEFAULT_CHANNELS`,
   `DEFAULT_MODULES`, both defined at `core/config.py:68-89`) seed the
   enabled lists.
2. Get the full schema via `get_schema()` (the cache described above).
3. Build a `registry` of **only the enabled** channels/modules — actually
   importing and instantiating them this time (`_get_registry_data()`,
   `core/config.py:183-258`) — because their `settings` dicts are the
   authoritative source of current defaults (the cache might be stale by a
   few seconds in theory; the registry always reflects what's about to
   load).
4. `sync_config()` (`core/config.py:457-472`) recursively merges the user's
   existing config with the schema — any structural key present in the
   schema but missing from the user's file gets added, existing user values
   are preserved.
5. For each of the four sections (`channels`, `user_channels`, `modules`,
   `user_modules`):
   - `sync_module_settings()` (`core/config.py:526-560`) prunes settings for
     modules that no longer exist on disk, and merges each *enabled*
     module's current settings schema into the config (adding new setting
     keys, keeping user-set values) — but **deliberately leaves disabled
     modules' settings untouched**, which is the mechanism that preserves
     your settings for a module you've temporarily turned off.
   - `reconcile_lists()` (`core/config.py:474-494`) figures out which names
     are "new" (on disk, but not yet in either the `enabled` or `disabled`
     list) and buckets them into `enabled` if they're one of the hardcoded
     defaults, `disabled` otherwise — this is how installing a new version
     of OpenLumara that adds a new built-in module doesn't silently turn it
     on for existing users, but does turn on new *default* modules for
     someone who never touched their config.
6. Save the synchronized config back to `config.yml`.

### Reading config values day to day

Two access patterns show up everywhere in the codebase:

```python
core.config.get("api", "url")               # global module-level helper
core.config.get("model").get("temperature") # ...or dict-style chaining
```

```python
# ConfigManager: scoped access, used by every Module/Channel instance
self.config = core.config.ConfigManager(core.config.config, ["modules", "settings", self.name])
self.config.get("some_setting", default=True)
```

`ConfigManager` (`core/config.py:91-172`) is a small view object that
remembers a `base_path` and resolves `.get()`/`[]` relative to it — this is
what lets `modules/calculator.py`'s (hypothetical) `self.config.get("precision")`
just work without the module ever writing out
`modules.settings.calculator.precision` itself. Every `.get()` call also
calls `self.root_config.load()` first (`core/config.py:101`) — config is
always re-read from the live `StorageDict`, so changes made through
`/config set` take effect immediately without a restart.

## Commands: bypassing the AI entirely

`core.commands.Commands` (`core/commands.py:235`) is instantiated once per
channel (`core/channel.py:35`) and is what `Channel.send()`/`send_stream()`
check *first*, before anything touches the AI (see
[chapter 6, step 1](06_request_lifecycle.md#step-1-is-it-a-command)).

### Two ways a command gets registered

1. **Built-in commands** — a hardcoded dict, `BUILTIN_COMMANDS`
   (`core/commands.py:8-37`), covering things like `/status`, `/config`,
   `/restart`, `/new`, `/chats`. These are dispatched by an if/elif chain in
   `Commands._process_input()` (further down `core/commands.py`, not shown
   here — worth reading directly if you're adding a new built-in).
2. **Module commands** — any method decorated with `@core.module.command("name")`
   (see [chapter 4](04_modules_and_tools.md#the-coremodulecommand-decorator)).
   These are looked up dynamically per-instance in
   `get_commands()` (`core/commands.py:45-82`), which scans the global
   `core.module._command_registry` and keeps only handlers whose registered
   class matches an instance actually in `manager.modules` — so `/help`
   only ever lists commands from modules you actually have enabled.

### Authorization and "ghost" commands

```python
# core/commands.py:296-297
if not authorized and cmd[0] not in self.PUBLIC_COMMANDS:
    raise core.exceptions.UnauthorizedException(...)
```

`PUBLIC_COMMANDS = ("new", "clear", "status", "stop")`
(`core/commands.py:238`) are the only commands any channel can run without
an `authorized=True` flag — this is a channel-level decision (e.g. an
unauthenticated Telegram user vs. an authenticated one), passed in as
`commands_authorized` on `send()`/`send_stream()`.

Every command execution is also recorded into chat history as a synthetic
user message (`/status`) and assistant message (`[Command Output]:\n...`)
(`core/commands.py:310-316`) so the human sees it in their transcript — but
usually with `ghost=True`, meaning it's invisible to the AI
(`Chat.add(..., ghost=...)`, see [chapter 5](05_context_chat_storage.md)).
`_check_if_temporary()` (`core/commands.py:257-270`) decides this: commands
in `Commands.GHOST` (`core/commands.py:237`), commands whose
`@core.module.command(..., send_to_ai=False)` (the default), or *every*
command when `model.use_tools` is off, get ghosted. A module can opt a
command *into* AI visibility by passing `send_to_ai=True` — useful for a
command whose outcome the AI should actually reason about later in the
conversation.

### `/config`, the one command that edits the schema live

`_set_config_value()` / `_get_config_value()` (`core/commands.py:111-233`)
back the `/config` command. Setting a value under `modules.settings.<name>`
(path length ≥ 3, first segment `"modules"`) triggers
`manager.reload_module(module_name)` immediately after saving
(`core/commands.py:152-162`) — this is the live-reload path referenced in
[chapter 4](04_modules_and_tools.md): change a setting, and the module's
`on_shutdown()` → `on_ready()` → tool re-registration cycle
(`Manager.reload_module()`, `core/manager.py:400-430`) runs right away, with
no process restart.

Next: [8. Where to go next](08_where_to_next.md).
