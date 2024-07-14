### Basic Usage

#### Running Lua Scripts

To run a Lua script, you need to define the Lua code and execute it using the `/lua-run` command. (you can also use the alias `/lua`)
```
/lua data="universe" code="
local function hello(ctx)
   local message = string.format('Hello, %s!', (ctx.data or 'world'))
   return message
end

return hello(...)
" | /echo {{pipe}}
```
- Accessing the Return Value:
  a single return value from Lua is piped out for use. If you return a table, it will be stringified to work with STScript.

#### Passing Data and Arguments

When running Lua scripts, you can pass data and arguments that the script can use. accessible via `...`, you can use any parameter name in your functions, in the example `ctx.data` contains the data parameter, and unnamed arguments are accessible via `ctx.args`.

#### ST Context and JS Types

Lua scripts have access to the ST context via `SillyTavern.GetContext()`. You can use the `jstype()` function to get the real type of values passed from JS.
```lua
local ctx = SillyTavern.GetContext()
return string.format('Lua type: %s - Js type: %s', type(ctx), jstype(ctx)) -->> Lua type: userdata - Js type: object
```

#### Executing Async Functions

You can call another QR script and wait for an asynchronous function in JS to complete using :await().
```lua
local res = SillyTavern.GetContext().executeSlashCommands('/:LuaScripts.HelloWorld'):await()
return tostring(res.pipe) -- result is stored in res.pipe
```