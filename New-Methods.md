
Legand
| --- |
`?` = optional 

# synapmc
|  `synapmc:`  | Info | Return
| --- | --- |---|
| `roaming()` | Returns absolute path to `appdata/roaming/.jsmacros/` folder where synapmc saves and pulls data|  String |
| `closeAllContexts(boolean?)` |  Closes active JsMacros contexts. Pass true to keep the current script running| null |
| `getConfig()` | For getting synapmc's settings. |  list |
| `saveConfig(name, value)` | |  null |
| `getJsConfig()` |  For getting JsMacro's settings | list |
| `saveJsConfig(name, value)`  | |  null | 
| `openEditor(file, line)` |Opens a file in the ingame editor. |  null | 

**Most are subject to be moved.

## Tcp
|  `synapmc:port(<name or ip>)` | Info |  Return
|-----------------|-----------|----|
`send(type <string> , message <string>)` | Sends `{"type": "<type>", "message": "<message>"}` to connected applications. | null |
`log(message <string>) ` |  Short for `send("log", message)`. | null |
`sendRaw(json)` | Sends a Json string| null | 
`isConnected()` | Returns `true` if at least one application is connected. | Boolean
`clientInfo()` | Sends Client info to applications. | null |
`screenshot(name, resolution?, x?, y?, width?, height?)` | Sends an image to connected applications | Boolean |
`error(filename, lines, message)`| Sends a `ScriptError` message with the filename, list for lines and string. | null |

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

## Tags
| `Tag()` |
|-----------|
`list()` |
`add(name, dir)` |
`remove(<name>)` |
`toString("@mods/example.jar")` or `toString("@mod")` to get absolute path| 

### Default tags
| Tag | Path |
|-----|------|
| `@library` | `.jsMacros/scripts/library` |
| `@macros` | `.jsMacros/scripts/macros` |
| `@minecraft` | game directory |
| `@mods` | game directory + `/mods` |
| `@mod` | Alias of `@mods` |
| `@desktop` | |

# Jsmacros

## Client
| `Client:`  | Info |
| --- | --- |
| `getOS()` | Returns `windows`, `linux`, `mac` |
| `jsEdition` | Returns `legacy`, `community` or `reload` |
| `isFullscreen()`  | |
| `toggleFullscreen(enable)` | Doesn't always work yet |


## Textures
`ItemStackHelper` and `ItemStack` now have `getTexture()`
| `getTexture()` | Info |
| --- | --- |
| `getIdentifiers()` | Returns a list of identifiers 
| `export()` | Exports available files from the resource pack into `.jsmacros/assets/textures/assets/<namespace>/...`. Returns list 
| `replace(pngFile, optionalMcmetaFile)` | Replaces the `ItemStackHelper` or `ItemStack` with the new texture 
| `revert()` | Restores native rendering 

**Textures is highly subject to change


## Scoreboard Event
| `event:` | Info |
| --- | --- |
| `getText(line)` | Returns a TextHelper or `null` 
| `getLines()` | Returns TextHelpers list, including title 
| `setText(line, text)` | Replaces the line for that packet sent. Accepts a string or TextHelper 
| `addLine(line, text)` | Inserts a new row 
| `removeLine(line)` | Deletes an existing row 
| `cancel()` | Cancels the packet from updating the scoreboard
| `cancel(line or list)` |  Prevent only certain lines from updating

## Tooltip Event
Tooltip returns a read-only element, these methods are too return where they render on screen. Note they are constantly being rendered. Make sure event is joined else it will complain.

| `event:` |
| --- |
`getX()`
`getY()`
`getWidth()` 
`getHeight()`
`draw()`
`element`

Use event:setOnInt(Draw2D) to add draws right onto the the screen with tooltip. setOnInt will constantly re-render the draw. Possible to align with `box.alignVertically(event.element, "TopOnTop")` 

