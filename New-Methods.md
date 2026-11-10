Legend | Description
|---| ---|
`?`| Optional overload |
`[]` | Table |
`{}` | Either object or table |

# synapmc
|  `synapmc:`  | Info | Return
| --- | --- |---|
| `roaming()` | Returns absolute path to `appdata/roaming/.jsmacros/` folder where synapmc saves and pulls data|  String |
| `closeAllContexts(boolean?)` |  Closes active JsMacros contexts. Pass true to keep the current script running|  |
| `getConfig()` | For getting synapmc's settings. |  List |
| `saveConfig(name, value)` | |   |
| `getJsConfig()` |  For getting JsMacro's settings | List |
| `saveJsConfig(name, value)`  | |   | 
| `openEditor(file, line?)` |Opens a file in the ingame editor. |   | 

**Most are subject to be moved.

## Tcp
|  `synapmc:port(name or ip?)` | Info |  Return
|-----------------|-----------|----|
`send(type <string> , message <string>)` | Sends `{"type": "<type>", "message": "<message>"}` to connected applications. |  |
`log(message <string>) ` |  Short for `send("log", message)`. |  |
`sendRaw(json)` | Sends a Json string|  | 
`isConnected()` | Returns `true` if at least one application is connected. | Boolean
`clientInfo()` | Sends Client info to applications. |  |
`screenshot(name, resolution?, x?, y?, width?, height?)` | Sends an image to connected applications | Boolean |
`error(filename, [lines], message)`| Sends a `ScriptError` message with the filename, list for lines and string. |  |

`synapmc:port(nil)` sends to all connected applications.


## Downloads
| `synapmc:download(url,overwrite?)` | Save Directory 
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

**Likely to be removed

# Jsmacros

## Client
| `Client:`  | Return |
| --- | --- |
| `getOS()` |  `windows`, `linux` or `mac`  |
| `jsEdition` | `legacy`, `community` or `reload` |

**Will be moved into JsMacros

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
| `cancel({line})` |  Prevent only certain lines from updating

## Tooltip Event
Tooltip returns a read-only element, these methods are too return where they render on screen. Note they are constantly being rendered. Make sure event is joined else it will complain.

| `event:` |
| --- |
`getX()`
`getY()`
`getWidth()` 
`getHeight()`
`draw({elements})`
`element`

Use event:setOnInt(Draw2D) to add draws right onto the the screen with tooltip. setOnInt will constantly re-render the draw. Possible to align with `box.alignVertically(event.element, "TopOnTop")` 

