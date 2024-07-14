The core of the koro package is the stages themselves. A `Stage` object is treated as a set of the parts and devices contained within the stage, and also stores its editor profile (the selection between Beginner, Intermediate, and Expert immediately after selecting **Edit**), theme, and whether tilt lock is enabled.

# Level properties

## `EditUser`

`EditUser` is an enumeration representing the different editor profiles that can be selected in the editor. This enumeration has four values:

* `BEGINNER`
* `INTERMEDIATE`
* `EXPERT`
* `PROTECTED`
  * This editor profile is not accessible by default, but is set on many of the stages that are part of the base game. Attempting to open a stage with this editor profile will cause an empty stage to load.

## `Theme`

`Theme` is an enumeration representing the different level themes available to choose from. This enumeration has thirteen values:

* `HAUNTED_HOUSE_DARKNESS`
* `NIGHT_CITY`
* `THE_EMPTY_LOT`
* `NEIGHBORS_HOUSE`
* `SIZZLIN_DESERT`
* `CHILL MOUNTAIN`
* `OCEAN TREASURE`
* `SPACE STATION`
* `STUMP_TEMPLE`
* `TUTORIAL`
* `CANDY_ISLAND`
* `HAUNTED_HOUSE`
* `CITY`

`Theme` members also have a property called `decorations_available` which is the number of decoration models present within the theme.

# Parts and Devices

`BasePart` is the base class for all parts and devices. It intrinsically stores a position (`x_pos`, `y_pos`, `z_pos`) and rotation (`x_rot`, `y_rot`, `z_rot`). The cost of placing, in terms of Kororin Points (the bar at the bottom of the editor, presumably created to prevent massive levels from causing lag or memory issues) is also stored in `cost`.

## Models

There are three enumerations of models contained in the package, each representing models from a different catalog. These model enumerations are theme&hyphen;agnostic, so do not need to be updated if changing a stage's theme. There also exists a type alias called `Model` which encompasses all three model enumerations.

### `PartModel`

`PartModel` contains 64 models typical for parts. These correspond to `EMB_##.bin`.

* `Tile10x10`
* `Tile20x20`
* `TileA30x30`
* `TileB30x30`
* `Tile10x90`
* `Tile20x90`
* `TileA30x90`
* `TileB30x90`
* `Tile90x90`
* `MagmaTile`
* `SlipperyTile`
* `StickyTile`
* `Wall10x10`
* `Wall10x20`
* `Wall10x30`
* `Wall10x90`
* `Wall5x30`
* `Wall30x15`
* `DecorativeWallA`
* `DecorativeWallB`
* `InvisibleTile`
* `HillA`
* `HillB`
* `HillC`
* `ObstacleHill`
* `HillWallA`
* `HillWallB`
* `HillWallC`
* `Arch`
* `ArchWall`
* `CurveS`
* `CurveM`
* `CurveL`
* `SpiralSet`
* `RoundPillar`
* `CurveWallS`
* `CurveWallM`
* `CurveWallL`
* `SpiralWallA`
* `SpiralWallB`
* `StraightRailA`
* `StraightRailB`
* `CurveRail`
* `ArchRail`
* `StraightRailLA`
* `StraightRailLB`
* `CurveRailL`
* `ArchRailL`
* `FunnelPipe`
* `StraightPipe`
* `CurvePipe`
* `SpiralPipe`
* `Tunnel`
* `Bridge`
* `RampA`
* `RampB`
* `Turnover`
* `DecorativeTile`
* `GuardTile`
* `MouseHole`
* `Hole30x30`
* `HoleA90x90`
* `HoleB90x90`
* `HoleC90x90`

### `DecorationModel`

Decoration models are stored separately from other part models, and vary much more by theme. These correspond to `EME_##.bin`

* `Decoration01`
* `Decoration02`
* `Decoration03`
* `Decoration04`
* `Decoration05`
* `Decoration06`
* `Decoration07`
* `Decoration08`
* `Decoration09`
* `Decoration10`
* `Decoration11`
* `Decoration12`

### `DeviceModel`

These models are intended to be used by the game's various devices. These correspond to `EGB_##.bin`

* `Start`
* `Goal`
* `Crystal`
* `Respawn`
* `MovingTile10x10`
* `MovingTile20x20`
* `MovingTile30x30`
* `MovingTile30x90`
* `MovingTile90x90A`
* `MovingTile90x90B`
* `MovingTile10x10Switch`
* `MovingTile20x20Switch`
* `MovingTile30x30Switch`
* `MovingTile30x90Switch`
* `MovingTile90x90ASwitch`
* `MovingTile90x90BSwitch`
* `MovingFunnelPipe`
* `MovingStraightPipe`
* `MovingCurveS`
* `MovingCurveM`
* `MovingCurveL`
* `SlidingTile`
* `ConveyorBelt`
* `EndMagnet`
* `StraightMagnet`
* `CurveMagnetL`
* `CurveMagnetS`
* `DashTunnelA`
* `DashTunnelB`
* `SeesawLBlock`
* `SeesawIBlock`
* `AutoSeesawLBlock`
* `AutoSeesawIBlock`
* `Cannon`
* `Drawbridge`
* `Turntable`
* `Bumper`
* `PowerfulBumper`
* `Thorn`
* `Gear`
* `Fan`
* `PowerfulFan`
* `TimerFan`
* `Spring`
* `Punch`
* `Press`
* `Scissors`
* `MagnifyingGlass`
* `UpsideDownStageDevice`
* `UpsideDownBall`
* `SmallTunnel`
* `BigTunnel`
* `ToyTrain`
* `EndTracks`
* `LeftTracks`
* `RightTracks`
* `StraightTracks`
* `Warp`
* `BlinkingTile`
* `MelodyTileLowG`
* `MelodyTileLowGSharp`
* `MelodyTileLowA`
* `MelodyTileLowASharp`
* `MelodyTileLowB`
* `MelodyTileC`
* `MelodyTileCSharp`
* `MelodyTileD`
* `MelodyTileDSharp`
* `MelodyTileE`
* `MelodyTileF`
* `MelodyTileFSharp`
* `MelodyTileG`
* `MelodyTileGSharp`
* `MelodyTileA`
* `MelodyTileASharp`
* `MelodyTileB`
* `MelodyTileHighC`
* `MelodyTileHighCSharp`
* `MelodyTileHighD`
* `MelodyTileHighDSharp`
* `MelodyTileHighE`
* `MelodyTileHighF`
* `MelodyTileHighFSharp`
* `MelodyTileHighG`
* `KororinCapsule`
* `GreenCrystal`
* `Ant`
* `MovingTile20x20Wall`
* `MovingTile30x30Wall`
* `CannonArrow`
* `ConveyorBeltArrows`
* `BlueLine`
* `OrangeLine`
* `CubicTextBox`
* `WallTextBox`
* `QuestionMark`

## Parts

As parts have no intrinsic behavior other than being stationary, solid models, they all use a single class: `Part` (not to be confused with `BasePart`). The appearance of the part is controlled by the `shape` property, which can take any `PartModel` or `DecorationModel`.

## Devices

Devices have varying behavior and therefore also vary in the parameters that they take. Note that some devices which are listed separately in&hyphen;game are grouped together in this package; this is most commonly the case because of shared behaviors in devices where differentiating via a property is more intuitive than having an entirely separate class.

### Special values

Many devices use special types for their extra properties. Special types used by only a single device are covered alonside the device that uses them. Some types, though, are used by many devices and need to be described indepenently of any particular device.

#### `Speed`

`Speed` is an enumeration that contains three values corresponding to the three movement speeds selectable for moving objects.

* `SLOW`
* `NORMAL`
* `FAST`

#### `MovementTiming`

Some devices have configurable timings, which allow for different instances of the same device to act at different times.

* `A`
* `B`
* `C`

### `Start`

Marks the starting point of the stage. Has no extra properties.

### `Goal`

Marks the end point of the stage. Unintuitively, multiple goals cannot be placed in the same stage (all but the first are non&hyphen;functional). Has no extra properties.

### `ProgressMarker`

This class encompasses both crystals and respawns/checkpoints, as they share a sub&hyphen;menu within the editor. Has a single extra property, `progress`, which stores the number associated with the device. This value should be odd for crystals and even for respawns. Multiple respawns with the same number are not allowed, and progress values above 10 are broken.

### `MovingTile`

This class encompasses all twelve moving tiles as well as the moving funnel pipe and moving straight pipe. It has a `shape` property designating its appearance. Notably this does not match the device model for the moving tiles; `PartModel`s are used instead. The list of allowed models is as follows:

* `Tile10x10`
* `Tile20x20`
* `TileA30x30`
* `TileA30x90`
* `Tile90x90`
* `HoleB90x90`
* `FunnelPipe`
* `StraightPipe`

The `speed` parameter controls how fast the tile moves. This is handled differently to other moving devices, as it moves in a straight line rather than rotating around a point. For this reason, any numeric value can be used to set the speed of the moving tile. `SLOW`=0.5, `NORMAL`=1.0, `FAST`=1.5. The `switch` property controls whether the tile must be touched before it will move (indicated in&hyphen;game by an orange line rather than a blue line). A switch cannot be applied to a moving pipe. The `walls` parameter controls which walls are present for the 20&times;20 and 30&times;30 moving tiles.

#### `Walls`

A special flag used by the moving tile to store which walls are attached.

* `BACK`
* `FRONT`
* `LEFT`
* `RIGHT`

### `MovingCurve`

Used by all three moving curves. It has a `speed` attribute that takes an enum value of `Speed`, and a `shape` attribute which can be `PartModel.CurveS`, `PartModel.CurveM`, or `PartModel.CurveL`.

### `SlidingTile`

No special attributes.

### `ConveyorBelt`

Has a `reversing` flag that controls whether the conveyor belt reverses direction every few seconds.

### `Magnet`

Is comprised of multiple segments, and acts as a mutable sequence of its segments. Inherits its position and rotation from the final segment.

#### `MagnetSegment`

A single segment from a magnet. This is also a device itself. Has a `shape` which can be one of `DeviceModel.EndMagnet` (should only be at the ends), `DeviceModel.StraightMagnet`, `DeviceModel.CurveMagnetL`, `DeviceModel.CurveMagnetS`.

### `DashTunnel`

Has a `shape` which is either `DeviceModel.DashTunnelA` or `DeviceModel.DashTunnelB`.

### `SeesawBlock`

Has a `shape` which is either `DeviceModel.SeesawLBlock` or `DeviceModel.SeesawIBlock`. Can be set to move on a fixed timer instead of following the tilt of the stage by setting `auto` to `True`.

### `Cannon`

No special attributes.

### `Drawbridge`

No special attributes.

### `Turntable`

Has a `speed` attribute.

### `Bumper`

`powerful` attribute controls bump force.

### `Thorn`

No special attributes.

### `Gear`

Has a `speed` attribute.

### `Fan`

Its `wind_pattern` can be set to `DeviceModel.Fan`, `DeviceModel.PowerfulFan`, or `DeviceModel.TimerFan`.

### `Spring`

No special attributes.

### `Punch`

Has a `timing` attribute which takes a value from the `MovementTiming` enum.

### `Press`

Has a `timing` attribute.

### `Scissors`

Has a `timing` attribute.

### `MagnifyingGlass`

No special attributes.

### `UpsideDownStageDevice`

No special attributes.

### `UpsideDownBall`

No special attributes.

### `SizeTunnel`

Its `size` can be either `DeviceModel.SmallTunnel` or `DeviceModel.BigTunnel`

### `ToyTrain`

Defines its tracks just like how a magnet defines its segments. Unlike a magnet, the position and rotation are that of the train itself. When using the constructor, the iterable of tracks is specified by the `tracks` keyword argument, defaulting to empty.

#### `TrainTrack`

Just like `MagnetSegment`, but the available shapes are instead `DeviceModel.EndTracks`, `DeviceModel.LeftTracks`, `DeviceModel.RightTracks`, and `DeviceModel.StraightTracks`.

### `Warp`

Has a specified destination with the same format as a moving tile. The corresponding warp tile that completes the loop has the same attributes as the primary, but prefixed with `return_`.

### `BlinkingTile`

Has a `timing` attribute.

### `MelodyTile`

Has a `note` attribute, which can be any of the device models for the melody tile:

* `MelodyTileLowG`
* `MelodyTileLowGSharp`
* `MelodyTileLowA`
* `MelodyTileLowASharp`
* `MelodyTileLowB`
* `MelodyTileC`
* `MelodyTileCSharp`
* `MelodyTileD`
* `MelodyTileDSharp`
* `MelodyTileE`
* `MelodyTileF`
* `MelodyTileFSharp`
* `MelodyTileG`
* `MelodyTileGSharp`
* `MelodyTileA`
* `MelodyTileASharp`
* `MelodyTileB`
* `MelodyTileHighC`
* `MelodyTileHighCSharp`
* `MelodyTileHighD`
* `MelodyTileHighDSharp`
* `MelodyTileHighE`
* `MelodyTileHighF`
* `MelodyTileHighFSharp`
* `MelodyTileHighG`

### `TextBox`

Used in the tutorial to make Anthony interrupt gameplay. Its `shape` can be either `DeviceModel.CubicTextBox` or `DeviceModel.WallTextBox`. It has a `text_id` attribute that controls what string to display, although allowed values are unknown.

### `KororinCapsule`

Only appears on the world map or in test mode.

### `GreenCrystal`

Only appears on the world map or in test mode.

### `Ant`

Only appears on the world map or in test mode.