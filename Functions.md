## synapmc
|  `synapmc:` | Info |
| --- | --- |
| `roaming()` | Returns absolute path to `appdata/roaming/.jsmacros/` folder where synapmc saves and pulls data|
| `closeAllContexts(boolean)` | Closes active JsMacros contexts. Pass true to keep the current script running|
| `getConfig()` | For getting synapmc's settings. |
| `saveConfig(name, value)` |  |
| `getJsConfig()` | For getting JsMacro's settings |
| `saveJsConfig(name, value)`  | |


## Tcp
|  `synapmc:port(<name or ip>)` | Info |
|-----------------|-----------|
`send(type <string> , message <string>)` | Sends `{"type": "<type>", "message": "<message>"}` to connected applications.
`log(message <string>) ` |  Short for `send("log", message)`.
`sendRaw(json)` | Sends a Json string
`isConnected()` | Returns `true` if at least one application is connected.
`clientInfo()` | Sends Client info to applications.
`screenshot(name, resolution, x, y, width, height)` | Sends an image to connected applications
`error(filename, lines, message)`| Sends a `ScriptError` message with the filename, list for lines and string.

`synapmc:port(nil)` sends to all connected applications.


## Downloads
| `synapmc:download(url,overwrite)` | Save Directory 
|-----------------|------------|
| `mod()` | `.minecraft/mods/` 
| `extension()` |  extension directory 
| `macro(filepath, name)` |  `.jsmacros/scripts/macros/<filepath>` 
| `script(folder, name)` |  `.jsmacros/scripts/<filepath>`
| `image(filepath)` |`.jsmacros/assets/images/<filepath>`
| `sound(filepath)` | `.jsmacros/assets/sounds/<filepath>`
| `exe()` | `~/Desktop/` 
| `appimage()` | `~/Desktop/` 

**Returns** absolute path on success, `null` on failure.

## Client

| `SClient:`  | Info |
| --- | --- |
| `getOS()` | Returns `windows`, `linux`, `mac` |
| `jsVersion()` | Returns `legacy`, `community` ,`reload` |
| `isFullscreen()`  | |
| `toggleFullscreen(enable)` | Doesn't always work yet |


## Tags

| `Tag()` |
|-----------|
`list()` |
`add(name, dir)` |
`remove(<name>)` |
`toString("@mods/example.jar")` or `toString("@mod")` to get absolute path| 

### Default tags:
| Tag | Path |
|-----|------|
| `@library` | `.jsMacros/scripts/library` |
| `@macros` | `.jsMacros/scripts/macros` |
| `@minecraft` | game directory |
| `@mods` | game directory + `/mods` |
| `@mod` | Alias of `@mods` |
| `@desktop` | |

## Extra 

| Method | Info |
|-----------------|-----------|
| `SEditor.open(file, line)` |  Opens a file in the ingame editor. |