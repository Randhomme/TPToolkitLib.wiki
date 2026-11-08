# World Objects

On this page, you will find informations about the data found inside world object files (.wot). The world object structure is as follow :
- AIENTITYDEFINITION
- RENDERENTITYDEFINITION
- PHYSICSDEFINITION
- COLLISIONDEFINITION
- CUSTOMINFODEFINITION

## Properties
Each definition has properties defined by a name, a type and a value. You can find details about the types below, as well as the expected values.

### Float
`Float` is a number between `-340282346638528860000000000000000000000` and `340282346638528860000000000000000000000`

### String
`String` is a single quoted string. The string can be empty depending on the property.

## AIENTITYDEFINITION
This section lists all the factories available for the AIENTITYDEFINITION, and their properties (name, type, value).

### DragonAI
#### Default SightRange
`Float` type.

### GunAI
#### Is Lobbing Gun
`Bool` type. `True` makes the gun usable as a lobbing gun (click on the gun icon, then on the etherium). Works better with `BulletAffectedByGravity` set to `True` in `GunCustomInfoFactory`.
#### Is MineLaying Gun
`Bool` type. `True` makes it work like a starmine (click on the gun icon to launch). The gun will not rotate anymore. It doesn't really do anything else ...
#### Is TorpedoLauncher Gun
`Bool` type. `True` makes it work like a torpedo launcher. The gun only rotates horizontally, the reloading time starts as soon as the gun starts firing, and the gun will not be able to target some enemies, like dragons and islands.
#### Is PointDefense Gun
`Bool` type.

### IslandAI
#### Default SightRange
`Float` type.

### MineAI
#### Default SightRange
`Float` type.

### ShipAI

### SpaceAnimalAI

### SpaceObjectAI

### VolcanoAI