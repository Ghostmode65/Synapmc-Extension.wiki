Small less-reliable patches for different Editions

### Methods
| Method | Info | Edition
|---|---| ---|
| `World.getScoreboards().getText(line)` | Returns Texthelper from scorebaord, from line 0-15 | Legacy 1.21 - 1.21.1
| `SliderWidgetHelper` | Fixed missing labels | All
| `SliderWidgetHelper` | Fixed missing texture| Legacy 1.20.1
| `surfaceBuilder.rotateToPlayer()` | No longer is flipped, would always face away from player. | Legacy
| `surfaceBuilder.bindToEntity()` | Correctly follows the entity | Legacy , Reloaded
| `surfaceBuilder.rotateCenter()` | Never actually rotates | All?
| `surfaceBuilder.renderBack(true)`| not rendering backside
| `TextBuilder.withCustomClickEvent()` | Adding multiply click events in the same message crashes | All?

