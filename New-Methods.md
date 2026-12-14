Legend | Description
|---| ---|
`?`| Optional overload |
`[]` | Table |
`{}` | Either object or table |

# synapmc
|  synapmc:  | Info | Return
| --- | --- |---|
| `roaming()` | Returns absolute path to `appdata/roaming/.jsmacros/` folder where synapmc saves and pulls data|  String |
| `closeAllContexts(boolean?)` |  Closes active JsMacros contexts. Pass true to keep the current script running|  |
| `getConfig()` | For getting synapmc's settings. |  List |
| `saveConfig(name, value)` | |   |
| `getJsConfig()` |  For getting JsMacro's settings | List |
| `saveJsConfig(name, value)`  | |   | 
| `version()` | Returns synapmc version | int  | 

**Most are subject to be moved.

## Tcp
|  synapmc:port(name or ip?) | Info |  Return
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
| synapmc:download(url,overwrite?) | Save Directory 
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


# Jsmacros

## Chat

 Chat | Info |
| --- | --- |
| `toText(text)` | Short for `Chat.createTextHelperFromString(text)` |
| `getActionbar()` | Reads the last action bar message or null if one has yet to ever be sent |
| `copyToClipboard(string)` | Restored on community edition | 

| CommandManager | Info |
| --- | --- |
| `isValidCommand(command)` |  Returns boolean if in command list |

| textHelper | Info
|--------------|------------|
| `getClickEvent()` | returns action type as `.action` and its corresponding value as one of the following: `.command` , `.path` , `.url` , `.page`, `.value`. Likely to be changed it so its just `.value` for all 5 types
| `withCustomClickEvent()`| now works on surfaceBuilder and Draw2Ds by right clicking |

## Client
| Client:  | Return |
| --- | --- |
| `getOS()` |  `windows`, `linux` or `mac`  |
| `jsEdition` | `legacy`, `community` or `reload` |

**Will be moved into JsMacros

## JsMacros

| JsMacros  | Return |
| --- | --- |
| `openEditor(file, line?)` |Opens a file in the ingame editor. |   | 
| `.version` | Returns JsMacro's api version | 

## Hud

| Hud | Info | Return
| --- | --- | --- |
| `getScaledWidth()` + `getScaledHeight()`  | Window/Guiscale factor | int |

| alignable | Info |
| --- | --- |
| `jointAlign(parentX, xAlignment, xOffset?, parentY, yAlignment, yOffset?)`| Aligns the element's X and Y to separate parents. |
| `stackVertical({elements}, alignment, padding)` | Places elements into an array starting from the parent |
| `stackHorizontal({elements}, alignment, padding)` | Places elements into an array starting from the parent |
| `stackY([elements], alignment, padding)`| aliases stackVertical.
| `object:stackX([elements], alignment, padding)` | aliases stackHorizontal.

More alignment options. Alignment accepts the original `leftOnRight`, `bottomOnTop`, `25%On75%`, etc, as well as these aliases.

| Alias | Alignment |
| --- | --- |
| left | leftOnLeft |
| leftSide | rightOnLeft |
| right | rightOnRight |
| rightSide | leftOnRight |
| center | centerOnCenter |
| top | topOnTop |
| above | bottomOnTop |
| bottom | bottomOnBottom |
| under | topOnBottom |

| ClickableWidgetHelper | Info |
| --- | --- |
| `scaleToText(padding?)` | Sets button width to TextHelper width with padding on each side. |

| CyclingButtonWidgetHelper | Info |
| --- | --- |
|`scaleToText(padding?)` | Sets button width to TextHelper width with padding on each side. Cycling buttons measure the widest string from the table |
| `getLargestTextWidth()` | Returns the TextHelper with the largest width|

`Screen`
|`addKeybindButton`|
|`addScrollingFrame(x, y, width, height, color, alpha)`|

Draw2d | Info | Return
| --- | --- | --- |
`rotate(rotation,center)` | Combines setRotation and setRotateCenter | |

Draw3d | Info | Return
| --- | --- | --- |
| `mergeCuboids()` | attempts to merges 3D boxes within a draw to improve performance. Call again after editing boxs | mergeCuboids
|`sphereBuilder()`| Build different 2d or 3d spheres | sphereBuilder

| `cyclingButton` | Info |
| --- | --- |
| `getLargestTextWidth()` | Returns the TextHelper with the largest width|

| `RectHelper` | Info | Returns
| --- | --- |--- |
| `roundCorners(amount,[corners]?)` | individually select which corners to round with an array {1, 2 ,3 ,4}. Clockwise with corner 1 starting at top left. | |
| `addBorder(color, alpha, thickness)` | Surrounds the rectangle in lines| BorderHelper


| `surfaceBuilder` | Info
| --- | --- |
| `setBorder(boolean, color)` | helps visualize what the fuck your doing.
| `rotateWithEntity(boolean)` | |
| `rotateToPlayer(rotateToPlayer,clampPitch)` | |
| `alignToEntityHitbox(side,rotateToSide)` | does not overwrite boundOffset
| Sides | `"feet"` , `"head"` , `"front"` , `"back"` , `"leftSide"` , `"rightSide"`

### [Custom Class]

| BorderHelper | Info |
| --- | --- |
| `getLines()` | `.top`, `.bottom`, `.left`, `.right` to access lines  |
| `reAlign()` | Updates lines after the rectangle moves or resizes. |

| KeybindButton | Info |
| --- | --- |
`setKey(keybind)` | |

| sphereBuilder | Info |
| --- | --- |
| `setBlock(blockpos) `|
| `setRadius() `|
| `offset(x,y,z) `|
| `setColor(color,alpha) `|
| `setFillColor(color, alpha) `|
| `cull(Boolean) `| render behind blocks
| `fillSphere(Boolean) `| hightlight inner part of the Sphere 
|Types| |
| `doCircle(Boolean)` | renders as a 2d circle instead of 2d
| `doCylinder(Boolean,height) `|
| `doSphere(Boolean)`|
| `setSmooth(Boolean)`| blocky or straight
| `build() `|
| `buildAndAdd() `|

Most of these return self so you can chain.

| `addScrollingFrame(x, y, width, height, color, alpha)` | Info 
|------|--------|
| `getFrame()` | 
| `getScrollBar()` |
| `setZIndex(value)`|
| `setCanvasSize(height)` | If your want more scroll edit this.
| `getCanvasSize()` |
| `setScroll(amount)` | go up and down the page.
| `getScroll()` |  how far down the canvas you’re viewing.
| `remove()` |


| `ScrollRect` | 
|------|
| `setPos(x, y)`|
| `setSize(width, height)`|
| `setColor(color, alpha)`|
| `setBorder(enabled, color, thickness)`|
| `roundCorners(radius,[corners]?)`|
| `setVisible(enabled)`|
| `getX()`|
| `getY()`|
| `getHeight()`|
| `getWidth()`|


| `ScrollBar` | Info 
|------|--------| 
| `setColor(color, alpha)`|
| `setWidth(width)`|
| `offset(x, y)`|
| `setFillColor(color, alpha)`|
| `addSeparator(color, alpha, thickness)`|
| `roundCorners([radius])`|
| `flipPosition()`|
| `getPosition()`| (`"left"`/`"right"`)|
| `getWidth()` |

## JavaUtils

JavaUtils | Info |
| --- | --- |
| `generateUUID()` | Returns a random UUID in the standard format |

## Player

| inventory | Info | Return
| --- | --- | --- |
| `containerBoundingBox()` |  `.x`, `.y`, `.width`, `.height` | ContainerBounds |

`ContainerBounds:` x and y should be 0, to overlay over container. <br>
`addBox(0,0,ContainerBounds.width, ContainerBounds.height):align(center,center)` 

itemStackHelper | Info |
| --- | --- |
| `isDamaged(percentage)` | Returns true when the item is damageable and is below the supplied percentage.

### [Custom Class]

| villagerInventory | Info |
| --- | --- |
| `findTrade(nameOrId, select)` | If `select` is true, selects the found offer|
| `tradeHelper.canTrade()` |

| recipeInventory | Info |
| --- | --- |
| `getVanillaRecipes()` |
| `getVanillaRecipe(id)`|

## World

| BlockPosHelper | Info
| --- | --- |
| `blockPos.getCenter(yOffset?)` | Pos3D of the center of the block

`EntityHelper` | Info
| --- | --- |
| `isMob()`  |
| `isPassive()`|
| `closestEntity(entityType, distance?)` | Similar to World:getEntities() |
| `findGroundBlock(maxDistance?)` | Finds the first block below the entity's feet. |

## Events 

### Scoreboard 
| event: | Info |
| --- | --- |
| `getText(line)` | Returns a TextHelper or `null` 
| `getLines()` | Returns TextHelpers list, including title 
| `setText(line, text)` | Replaces the line for that packet sent. Accepts a string or TextHelper 
| `addLine(line, text)` | Inserts a new row 
| `removeLine(line)` | Deletes an existing row 
| `cancel()` | Cancels the packet from updating the scoreboard
| `cancel({line})` |  Prevent only certain lines from updating

### Tooltip Event
Tooltip returns a read-only element, these methods are too return where they render on screen. Note they are constantly being rendered. Make sure event is joined else it will complain.

| event: |
| --- |
`getX()`
`getY()`
`getWidth()` 
`getHeight()`
`element`

Use event:setOnInt(Draw2D) to add draws right onto the the screen with tooltip. setOnInt will constantly re-render the draw. Possible to align with `box.alignVertically(event.element, "TopOnTop")` 

# Changes

Method | Info
| --- |---|
| `inventory.getSlotUnderMouse()` | returns `-1` when no slot is hovered or the inventory screen is closed rather then erroring|
| `inventory.getContainerTitle()` | Returns TextHelper instead of string now |
| `World.getCurrentServerAddress()` | `.address`, `.ip`, `.port`, and `.string` = (the original `hostname/IP:port` socket string) |