## Tcp
|  `synapmc:port(<name or ip>)` | Info |
|-----------------|-----------|
`send(type <string> , message <string>)` | Sends `{"type": "<type>", "message": "<message>"}` to connected server.
`log(message <string>) ` |  Short for `send("log", message)`.
`sendRaw(json)` | Sends a Json string
`isConnected()` | Returns `true` if at least one server is connected.
`clientInfo()` | Sends Client info to a server.
`screenshot(name, resolution, x, y, width, height)` | Sends an image to connected servers 

`synapmc:port(nil)` sends to all connected servers.

## Repository
| `synapmc:repo(`<repo name/null>)` | Info |
|-----------|------|
`add(url <string to raw manifest> ,overwrite)` | Add a repo |
`addAll(urls)` | Add multiply repos |
`remove(name)` | Uninstall a script |
`list()` | List all scripts from a repo or in repo(name) as map with manifests values|
`getString(name, fromSource)` | Returns the raw string , useful for load() and getting callbacks|
`refresh()`| pulls the latest manifest |
`isInstalled(name)` | returns a true if installed|


## Install
| `synapmc:repo(name):install()` |
|-----------|
`script(name,save path)`
`jar(name)`
`exe(name)`

Finds the file name from manifest and downloads to a default location.
Check out [Repositories](../../wiki/Create Repositories) to see download locations|

## Downloads
| `synapmc:download()` | Save Directory 
|-----------------|------------|
`image(url, filepath)` | `jsMacros/assets/sounds/<filepath>`
`sound(url, filepath)` | `.jsMacros/assets/sounds/<filepath>`
`mod(url, filepath)`| `Multiply Launchers Supports/.minecraft/../mods/`
`synapmc:download(url, savePath, overwrite)` | Default Download |

**Returns** absolute path on success, `null` on failure.

## Tags
Default tags:

| `synapmc:tag()` |
|-----------|
`list()` |
`add(<name> , dir)` |
`remove(<name>)` |
`toString("@mods/example.jar")` or `toString("@mod")` to get absolute path| 

| Tag | Path |
|-----|------|
| `@library` | `.jsMacros/scripts/library` |
| `@macros` | `.jsMacros/scripts/macros` |
| `@projects` | `.jsMacros/projects` |
| `@minecraft` | game directory |
| `@mods` | game directory + `/mods` |
| `@mod` | Alias of `@mods` |
| `@images` | `.jsMacros/assets/images` |
| `@sounds` | `.jsMacros/assets/sounds` |

Quick way to create a universal path. will try to add more support later.

## Other 

| Method | Info |
|-----------------|-----------|
`roaming()`| returns absolute path to `/.jsmacros/` folder where all minecraft client's are in unity
`download(url <string>, savePath <string>, overwrite <boolean>)` | Downloads a script relative to roaming/.jsMacros/ <br> Returns filename

## Extra:
- Any script in `.jsmacro/script/load/` is ran at game launch