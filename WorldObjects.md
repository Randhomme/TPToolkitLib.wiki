On this page, you will find informations about the data found inside world object files (.wot).

# Structure

## Type
`Type` on the first line.  
It's a `String`, and it's the "name" of the world object. In vanilla, the `Type` is equal to the file name of the world object (`Ship_Navy_Torpedo` is in `Ship_Navy_Torpedo.wot`).

## "Has" section
`ConstData` section, 5 lines.  
This section contains the `Type` for each definition of the world object. If the `Type` is empty, the world object doesn't have the definition (`HasPhysics String ''` means there is no `PHYSICSDEFINITION` in the world object).  
The names set in this section should match the name of the definitions.

## Definitions
5 different "definitions" can be found in the world object :
- AIENTITYDEFINITION
- RENDERENTITYDEFINITION
- PHYSICSDEFINITION
- COLLISIONDEFINITION
- CUSTOMINFODEFINITION

Each definition has an `EntityType` of type `String`, and eventually a `FactoryType` of type `String`. If the `EntityType` is an empty string, there is no `FactoryType`.  
Each definition has a specific list of available `FactoryType`. You can find the list further in the documentation for each definition.

# Properties
Each `FactoryType` has properties defined by a name, a type and a value. You can find details about the types below, as well as the expected values.

## Float
`Float` is a number between `-340282346638528860000000000000000000000` and `340282346638528860000000000000000000000`

## Int
`Int` is a number between `-2147483648` and `2147483647`

## String
`String` is a single quoted string. The string can be empty depending on the property.

## Vector3
`Vector3` is made of 3 `Float` numbers, written as follow : `( x, y, z )`.

# AIENTITYDEFINITION
This section lists all the factories available for the `AIENTITYDEFINITION`, and their properties (name, type, value).

## DragonAI

### Default SightRange
`Float` type. The value defines how far it sees.

## GunAI

### Is Lobbing Gun
`Bool` type. `True` makes the gun usable as a lobbing gun (click on the gun icon, then on the etherium). Works better with `BulletAffectedByGravity` set to `True` in `GunCustomInfoFactory`.

### Is MineLaying Gun
`Bool` type. `True` makes it work like a starmine (click on the gun icon to launch). The gun will not rotate anymore. It doesn't really do anything else.

### Is TorpedoLauncher Gun
`Bool` type. `True` makes it work like a torpedo launcher. The gun only rotates horizontally, the reloading time starts as soon as the gun starts firing, and the gun will not be able to target some enemies, like dragons and islands.

### Is PointDefense Gun
`Bool` type. `True` makes the gun target close enemy projectiles (torpedos, mines). The gun will not respond to your commands anymore. It's not very useful with guns firing bullets that don't do anything to projectiles tho.

## IslandAI

### Default SightRange
`Float` type. The value defines how far it sees.

## MineAI

### Default SightRange
`Float` type. The value defines how far it sees.

## ShipAI

### Default SightRange
`Float` type. The value defines how far it sees. If the value goes far enough in the negatives, your ship will become invisible, creating a funny cinematic camera following your compass.

## SpaceAnimalAI
No properties

## SpaceObjectAI
No properties

## VolcanoAI
No properties

# RENDERENTITYDEFINITION
This section lists all the factories available for the `RENDERENTITYDEFINITION`, and their properties (name, type, value).

## RenderEntityFactory

### Distant


# PHYSICSDEFINITION

# COLLISIONDEFINITION

# CUSTOMINFODEFINITION