# 2. Entry point & startup

## `main.py`: turning argv into a running Manager

Everything starts at the bottom of `main.py`:

```python
# main.py:214-216
if __name__ == "__main__":
    import sys
    run_from_args(sys.argv[1:])
```

`run_from_args()` (`main.py:84-97`) wraps `asyncio.run(main_loop(arg_list))`
in a `while True` loop. This is what makes `/restart` work: `main_loop()`
returns the string `"restart"` when the manager wants to restart
(`main.py:80-82`, `core/manager.py:274-276`), and the outer loop just calls
`main_loop()` again instead of exiting. Anything else (including a normal
shutdown) hits the `else: exit()` branch.

`main_loop()` itself (`main.py:20-82`) does three things in order:

1. **Pre-parses `--config` and `--quiet`** with a throwaway `ArgumentParser`
   (`main.py:22-25`) so it knows which config file to load *before* the real
   argument parser exists — because the real parser's `--modules.settings.*`
   flags are generated *from* the config schema (see step 2).
2. **Loads config** via `core.config.load(pre_args.config)` (`main.py:32`),
   then builds a full `argparse` parser by recursively walking the config
   schema (`add_arguments_recursive()`, `main.py:109-171`) so that *every*
   config value — including module and channel settings — is also
   overridable as a command-line flag, e.g. `--modules.settings.memory.some_setting`.
   `override_config_with_args()` (`main.py:173-212`) then writes any
   provided values back into the live config dict.
3. **Constructs the `Manager` and runs it**:

```python
# main.py:77-82
manager = core.manager.Manager(cmdline_args=args)
result = await manager.run()
del(manager) # wipe it all
return result
```

Everything interesting happens inside `Manager.run()`.

## `Manager.__init__`: just state, no side effects

`Manager.__init__` (`core/manager.py:17-36`) only sets up empty containers —
`self.channels = {}`, `self.modules = {}`, `self.tools = []`, an `APIClient`
instance that isn't connected yet, etc. All the real work is deferred to
`run()`, which is `async` and can therefore `await` things like dependency
installation and module `on_ready()` hooks.

## `Manager.run()`: the boot sequence

Reading `core/manager.py:123-277` top to bottom:

1. **Mode flags.** `--pure` sets `self.pure_mode = True`; `--coder` sets
   `self.coding_mode = True` (`core/manager.py:129-132`). These are checked
   later to force `enabled_modules` to `[]` or `["coder"]` respectively
   (`core/manager.py:151-156`) — pure mode isn't a special code path, it's
   just "load zero modules."
2. **Storage init.** `self.savedata = core.storage.StorageDict("save", "msgpack")`
   (`core/manager.py:137`) — a small persisted dict used for things like
   "which channel was last active" across restarts.
3. **Figure out what's enabled.** Reads `channels.enabled` /
   `modules.enabled` (and the `user_*` equivalents) straight out of config
   (`core/manager.py:140-148`). `--cli` overrides the channel list to just
   `["cli"]`.
4. **Load channels**, always core channels before user channels
   (`_load_channels()`, `core/manager.py:59-89`, called at `core/manager.py:173`
   and `:193`). For each enabled channel this:
   - installs any missing pip dependencies declared on the class
     (`core.modules.install_module_deps()`, see below),
   - calls `core.modules.load(channels, core.channel.Channel, filter=enabled_channels, reload=True)`
     to get back the actual class objects,
   - instantiates each one (`channel(self, is_user_channel=...)`) and stores
     it in `self.channels[name]`.
5. **Pick the active channel.** If none is active yet, it tries to restore
   `savedata["last_channel"]`, falling back to `cli`, falling back to
   whatever was enabled first (`core/manager.py:175-189`). This is why
   OpenLumara "remembers" which channel you were last using.
6. **Load modules** the same way, via `_load_modules()`
   (`core/manager.py:91-121`). Per module this additionally calls
   `loaded_module._start()` (runs `on_ready()` and, if defined, spins up
   `on_background()` as an `asyncio` task — see `core/module.py:89-109`)
   and `self.load_module_tools(loaded_module)` to register its tool-call
   schema (see [chapter 4](04_modules_and_tools.md)).
7. **Uninstall dependencies** for anything that just got disabled
   (`core/manager.py:210-244`), so switching a module off also cleans up
   its pip packages if nothing else needs them.
8. **Start every channel's `run()` loop** as a background task, plus its
   push-queue consumer (`core/manager.py:246-252`):

   ```python
   await channel.on_ready()
   self._async_tasks.add(asyncio.create_task(channel.run()))
   self._async_tasks.add(asyncio.create_task(channel._start_push_queue()))
   ```

9. **`asyncio.gather(*self._async_tasks)`** (`core/manager.py:263`) — this is
   the actual "main loop." Every channel's `run()` (e.g. the CLI's
   `prompt_toolkit` input loop, or the WebUI's web server), every module's
   background task, and every push-queue consumer all run concurrently here
   until something cancels them.
10. **Shutdown.** However `gather()` exits (normally, via exception, or via
    `manager.shutdown()` being called from inside a command), the `finally`
    block calls `await self.shutdown()` (`core/manager.py:270-272`), which
    is double-shutdown-safe via `self._prevent_double_shutdown`
    (`core/manager.py:284-290`).

Note what's conspicuously *not* here: connecting to the AI API. There's a
commented-out `await self._initialize_api_connection()` at
`core/manager.py:255`. In practice the API connects lazily — the first time
a channel calls `self.send()` and finds `self.manager.API.connected` is
`False`, it tries once to connect (`core/channel.py:261-264`). This is
deliberate: a misconfigured or unreachable API must never prevent the rest
of the framework (channels, commands, `/status`) from starting up.

## How discovery actually works: `core.modules.load()`

Both `_load_channels()` and `_load_modules()` funnel through the same
generic function, `core.modules.load()` (`core/modules.py:221-298`). Given a
Python package (literally the imported `channels` or `modules` package
object) and a base class, it:

1. Iterates every submodule file with `pkgutil.iter_modules(package.__path__)`.
2. Skips any file not in the `filter` list (the enabled names) — **disabled
   modules are never even imported**, let alone instantiated.
3. Before importing, parses the file with `ast` to extract a `dependencies =
   [...]` class attribute *without executing the file*
   (`_extract_deps_from_file()`, `core/modules.py:31-50`) and checks whether
   those pip packages are installed (`_check_missing_deps()`,
   `core/modules.py:91-101`). If something's missing, the whole file is
   skipped with a one-time warning — this is what lets a module declare
   `dependencies = ["prompt_toolkit"]` (see `channels/cli.py:17`) and have
   OpenLumara install it automatically on first enable
   (`_install_deps()` / `install_module_deps()`, `core/modules.py:52-118`,
   called from `Manager._load_channels`/`_load_modules`).
4. Imports the module with `importlib.import_module()`, force-reloading it
   if `reload=True` (used on every full startup so config or code edits take
   effect without restarting the Python interpreter).
5. Walks every attribute of the imported module and keeps the ones that are
   classes subclassing `base_class` (`core.module.Module` or
   `core.channel.Channel`).
6. Wraps any exception from a broken file in a log message instead of
   crashing the whole framework, and remembers it in `reported_broken` so it
   only warns once (`core/modules.py:284-296`) — **one broken plugin file
   never takes down the rest of OpenLumara.**

This is the mechanism behind the README's claim that "modules are simple
python classes... very easy to develop for": there is no manifest file, no
`__init__.py` registration step. Put a class in `modules/your_thing.py` that
subclasses `core.module.Module`, add `"your_thing"` to `modules.enabled` in
`config.yml`, and it will be found, dependency-checked, instantiated, and
wired up.

Next: [3. Channels](03_channels.md).
