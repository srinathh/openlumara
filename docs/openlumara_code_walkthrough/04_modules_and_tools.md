# 4. Modules & tools

If channels are "how a human talks to OpenLumara," modules are "everything
the AI can do or know beyond raw next-token prediction." A module can:

- add text to the system prompt (`on_system_prompt`) or the end of the
  context (`on_end_prompt`),
- inject text into every user message before it's sent (`on_message_inject`)
  — used e.g. to attach timestamps,
- expose plain Python methods as AI-callable tools, with zero boilerplate,
- run a `/slash-command`,
- run a background `asyncio` task,
- declare pip dependencies that get auto-installed.

## `core.module.Module`: the base class

```python
# core/module.py:46-70 (abridged)
class Module:
    settings = {}
    unsafe = False
    dependencies = []

    def __init__(self, manager, is_user_module=False, channel=None):
        self.manager = manager
        self.channel = channel
        self.name = core.modules.get_name(self)
        self.disabled_tools = []
        self.config = ModuleConfig(self, self.settings, core.config.ConfigManager(...))
```

`unsafe = True` (set by modules like the shell modules) is purely
informational — it's a flag that settings UIs can use to warn the user
before they enable something like shell access. Nothing in the framework
enforces it; it's advisory.

`self.config` is a `ModuleConfig` (`core/module.py:9-44`) — a thin
`get()`/`set()` wrapper scoped to `modules.settings.<module_name>` (or
`user_modules.settings.<module_name>`) in the config file, so a module never
has to know or care about the full config tree shape.

### Lifecycle hooks

All of these are `pass`-by-default async methods you override selectively
(`core/module.py:118-155`):

| Hook | Called when | Return value used for |
|---|---|---|
| `on_ready()` | once, right after construction (`_start()`, below) | init work you'd normally do in `__init__`, but with `await` available |
| `on_shutdown()` | framework shutdown, or when the module is reloaded | cleanup (cancel tasks, close files) |
| `on_background()` | started as a fire-and-forget `asyncio.Task` if its body isn't empty | long-running loops (schedulers, pollers) |
| `on_system_prompt()` | every time `Manager.get_system_prompt()` assembles a prompt | text to prepend to the AI's system prompt |
| `on_end_prompt()` | every time context is built | text appended *after* history — good for fast-changing info like the clock, since it doesn't force history reprocessing when it changes |
| `on_message_inject()` | every time a message is added to chat | text silently appended to the *user's* message, so it's permanently part of history (e.g. timestamps) |
| `on_user_message(content)` | after a user message is added, before the AI is called | return `False` to short-circuit and prevent the AI from responding at all |
| `on_assistant_message(content)` | after the AI's final response is added | side effects (e.g. memory module deciding whether to save something) |
| `on_install()` / `on_uninstall()` | auto-installer adds/removes this module's pip deps | one-time setup/teardown tied to dependency install |

`_start()` (`core/module.py:89-109`) is what `Manager._load_modules()`
actually awaits: it calls `on_ready()` (catching and logging any exception
so one broken module can't take down startup), then, if `on_background` has
a non-trivial body, wraps it in `asyncio.create_task()` and registers it in
`manager._async_tasks` so it's cancelled on shutdown. "Non-trivial" is
determined by `is_empty_coroutine()` (`core/module.py:208-236`), which
inspects the function's source and checks whether its body is just `pass`,
`...`, or a docstring — this is why you *don't* have to override
`on_background` at all if you don't need it; the base no-op is detected and
simply never scheduled as a task.

### The `@core.module.command` decorator

```python
# core/module.py:162-184
def command(name, help=None, send_to_ai=False):
    def decorator(func):
        func._is_command = True
        func._is_temporary = (not send_to_ai)
        func._command_name = name.lower().strip()
        ...
        return func
    return decorator
```

Any method decorated with `@core.module.command("foo")` becomes reachable as
`/foo` from any channel, dispatched by `core.commands.Commands` (see
[chapter 7](07_config_and_commands.md)). `__init_subclass__`
(`core/module.py:72-80`) scans every module class as it's defined and
registers decorated methods in a module-level `_command_registry` dict, so
commands are discovered at *class definition time*, independent of whether
any instance exists yet.

## From method to tool: `Manager.load_module_tools()`

This is the part that makes modules "easy to develop for": you write a
normal async method with type hints and a docstring, and it becomes a
JSON-schema tool definition automatically. `load_module_tools()`
(`core/manager.py:710-793`), called once per module right after `_start()`
(`core/manager.py:113-114`):

1. Iterates every attribute defined directly on the module's class
   (`type(module).__dict__`), **skipping** anything private (`_`-prefixed),
   the `result()` helper, any `on_*` lifecycle hook, anything listed in
   `module.disabled_tools`, and anything marked `_is_command` (commands are
   never exposed to the AI as tools — they're a separate, human-only
   channel of control).
2. Parses the docstring with `Manager.parse_tool_docstring()`
   (`core/manager.py:631-708`), a small Google-style docstring parser that
   pulls `Args:` descriptions into a `{param_name: description}` dict and
   strips the `Args:`/`Returns:`/`Raises:` sections out of the text used as
   the tool's top-level description.
3. Inspects the function signature (`inspect.signature`) to map Python type
   hints to JSON schema types: `str`→`"string"`, `int`→`"integer"`,
   `bool`→`"boolean"`, `list`→`"array"`, `dict`→`"object"`, and anything
   unannotated defaults to `"string"`. Parameters without a default value
   are marked `"required"`.
4. Builds the final tool object with a namespaced name,
   `f"{module.name}_{func_name}"` (`core/manager.py:777`) — this is why tool
   names look like `calculator_calc` or `memory_save` in the AI's tool list,
   and it's also how `ToolcallManager` later figures out which module owns
   an incoming tool call (see below).
5. Appends it to `manager.tools` (the JSON schema list sent to the API) and
   `manager.tool_names`.

`unload_module_tools()` (`core/manager.py:795-804`) does the reverse by
filtering out anything whose name starts with `f"{module.name}_"` — used
when a module is toggled off or reloaded at runtime
(`Manager.reload_module()`, `core/manager.py:400-430`).

## Worked example: `modules/calculator.py`

```python
# modules/calculator.py:120-128
class Calculator(core.module.Module):
    """Lets your AI do simple calculations without relying on it's own intelligence"""

    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self._calc = SafeCalculator()

    async def calc(self, expression: str):
        return self.result(self._calc.evaluate(expression))
```

Walk through what happens for this one small method:

- Because `calc` isn't `_`-prefixed, isn't `result`, isn't `on_*`, and isn't
  decorated with `@command`, `load_module_tools()` picks it up and registers
  it as tool `calculator_calc`, with a single required string parameter
  `expression` (from the type hint) whose description comes straight from
  the `Args:` section of `SafeCalculator.evaluate()`'s docstring... except
  — worth noticing as a subtlety — `parse_tool_docstring()` reads
  `func_obj.__doc__`, i.e. `calc`'s *own* docstring, which here is empty. So
  in this specific case the tool ships with no description text; the
  parameter typing alone (`expression: str`) is what the AI sees. Compare
  this to a module where the docstring lives directly on the tool method
  itself if you want the AI to get a description.
- `self.result(...)` (`core/module.py:111-116`) is the standard way every
  tool wraps its return value: `{"status": "success"|"error", "content":
  data}`. This uniform shape is what lets `ToolcallManager` treat every
  tool's output the same way regardless of which module produced it.
- The actual math never touches Python's `eval()`. `SafeCalculator.evaluate()`
  (`modules/calculator.py:35-74`) parses the expression with `ast.parse()`
  and walks the resulting tree itself (`_visit()`,
  `modules/calculator.py:76-118`), only permitting a hardcoded whitelist of
  `ast.BinOp`/`ast.UnaryOp` node types mapped to Python `operator` functions.
  Anything else — a function call, a name lookup, an attribute access —
  raises `ValueError("Forbidden syntax element: ...")` before it's ever
  evaluated. The file's own comment (`modules/calculator.py:8`, "This one is
  completely written by AI. Sorry, but i hate math!") and the built-in
  `_tests()` method's security test cases
  (`modules/calculator.py:151-167`, trying `__import__('os').system(...)`,
  `eval('2+2')`, etc.) are worth reading if you want to see the threat model
  this class defends against: letting an LLM-controlled string reach a
  calculator without ever reaching arbitrary code execution.

That's the whole module. No registration file, no manual tool schema, no
plumbing — subclassing `core.module.Module`, adding it to `modules.enabled`,
and writing plain async methods is the entire authoring surface, exactly as
`README.md:61-116` promises for channels and `core/module.py` delivers for
modules.

## Modules with settings and background tasks

Two slightly richer examples worth a look on your own, since they show the
other module capabilities in context:

- `modules/scheduler.py:8-42` declares a `settings` dict with a `"select"`
  type (dropdown options), and `on_ready()` (`modules/scheduler.py:34-42`)
  starts a persistent dispatcher loop as an `asyncio.Task` rather than
  relying on `on_background()` — a valid alternative when a module wants
  finer control over its own task's lifecycle (it cancels the task itself in
  `on_unload()`).
- `modules/memory.py:8-35` shows `on_system_prompt()` being used to inject
  saved memories into every request — the mechanism `Manager.get_system_prompt()`
  (`core/manager.py:466-535`) collects from every loaded module and
  concatenates in "top/middle/bottom" order (memory is explicitly one of
  the modules always placed at the *top* of the prompt,
  `core/manager.py:523-524`).

Next: [5. Context, chat & storage](05_context_chat_storage.md).
