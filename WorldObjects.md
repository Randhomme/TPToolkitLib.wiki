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
Each definition has a specific list of available `FactoryType`. You can find the list further down in the documentation for each definition.

# Properties
Each `FactoryType` has properties defined by a name, a type and a value. You can find details about the types below, as well as the expected values.

## Bool
`Bool` is a boolean, with a value equal to `True` or `False`.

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
`Float`  
The value defines how far it sees.

## GunAI

### Is Lobbing Gun
`Bool`  
`True` makes the gun usable as a lobbing gun (click on the gun icon, then on the etherium). Works better with `BulletAffectedByGravity` set to `True` in `GunCustomInfoFactory`.

### Is MineLaying Gun
`Bool`  
`True` makes it work like a starmine (click on the gun icon to launch). The gun will not rotate anymore. It doesn't really do anything else.

### Is TorpedoLauncher Gun
`Bool`  
`True` makes it work like a torpedo launcher. The gun only rotates horizontally, the reloading time starts as soon as the gun starts firing, and the gun will not be able to target some enemies, like dragons and islands.

### Is PointDefense Gun
`Bool`  
`True` makes the gun target close enemy projectiles (torpedos, mines). The gun will not respond to your commands anymore. It's not very useful with guns firing bullets that don't do anything to projectiles tho.

## IslandAI

### Default SightRange
`Float`  
The value defines how far it sees.

## MineAI

### Default SightRange
`Float`  
The value defines how far it sees.

## ShipAI

### Default SightRange
`Float`  
The value defines how far it sees. If the value goes far enough in the negatives, your ship will become invisible, creating a funny cinematic camera following your compass.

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
`Bool`  
`True` makes the object's visual to be in the background. The object stays on the world map but looks far.

### Mesh Scene Name
`String`  
The name of the mesh scene used. It cannot be empty. Use `'NONE'` to not use any mesh scene.

# PHYSICSDEFINITION
This section lists all the factories available for the `PHYSICSDEFINITION`, and their properties (name, type, value).

# COLLISIONDEFINITION
This section lists all the factories available for the `COLLISIONDEFINITION`, and their properties (name, type, value).

## BoundingRenderEntity

### DetectionType
`String`  
The value cannot be empty and needs to be one of the following string :  
`'BoundingRenderEntity'`, `'Null'`, `'OBBTree'`, `'Defensive WeaponFire'`, `'Attackable WeaponFire'`

### ResponseType
`String`  
The value cannot be empty and needs to be one of the following string :  
`'Static Object'`, `'Ship'`, `'Null'`, `'Space Object'`, `'Asteroid'`, `'Bullet'`, `'Defensive WeaponFire'`, `'Attackable WeaponFire'`

### User defined sphere size
`Bool`  
`True` make it possible to define a sphere as collision, using a position and a radius.

### LocalPosition
`Vector3`  
The position x y z of the user defined sphere. This property exists only if `User defined sphere size` is set to `True`.

### Radius
`Float`  
The radius of the user defined sphere. This property exists only if `User defined sphere size` is set to `True`. It doesn't really make sense to have a negative value, but it's still technically allowed (the resulting sphere might be weird).

### UserDefinedBoundingBoxExtents
`Bool`  
`True` make it possible to define a bounding box as collision, using 2 `Vector3`.

### MinExtents
`Vector3`  
The first vector defining the custom bounding box. This property exists only if `UserDefinedBoundingBoxExtents` is set to `True`.

### MaxExtents
`Vector3`  
The second vector defining the custom bounding box. This property exists only if `UserDefinedBoundingBoxExtents` is set to `True`.

## BoundingSphere

### DetectionType
`String`  
The value cannot be empty and needs to be one of the following string :  
`'BoundingRenderEntity'`, `'Null'`, `'OBBTree'`, `'Defensive WeaponFire'`, `'Attackable WeaponFire'`

### ResponseType
`String`  
The value cannot be empty and needs to be one of the following string :  
`'Static Object'`, `'Ship'`, `'Null'`, `'Space Object'`, `'Asteroid'`, `'Bullet'`, `'Defensive WeaponFire'`, `'Attackable WeaponFire'`

### User defined sphere size
`Bool`  
`True` make it possible to define a sphere as collision, using a position and a radius.

### LocalPosition
`Vector3`  
The position x y z of the user defined sphere. This property exists only if `User defined sphere size` is set to `True`.

### Radius
`Float`  
The radius of the user defined sphere. This property exists only if `User defined sphere size` is set to `True`. It doesn't really make sense to have a negative value, but it's still technically allowed (the resulting sphere might be weird).

## Point

### DetectionType
`String`  
The value cannot be empty and needs to be one of the following string :  
`'BoundingRenderEntity'`, `'Null'`, `'OBBTree'`, `'Defensive WeaponFire'`, `'Attackable WeaponFire'`

### ResponseType
`String`  
The value cannot be empty and needs to be one of the following string :  
`'Static Object'`, `'Ship'`, `'Null'`, `'Space Object'`, `'Asteroid'`, `'Bullet'`, `'Defensive WeaponFire'`, `'Attackable WeaponFire'`

# CUSTOMINFODEFINITION
This section lists all the factories available for the `CUSTOMINFODEFINITION`, and their properties (name, type, value).

## AsteroidCustomInfoFactory

### Max Hit Points
`Int`  
The hit points of the asteroid before being destroyed. Negative value works.  
The asteroid is only destroyed when taking a positive amount of damage higher than its current hit points.

### WorldObject To Create Upon Death 0-9
`String`  
A `WorldObject` type, or an empty string. It's case sensitive. The specified `WorldObject` needs `CUSTOMINFODEFINITION` to be `AsteroidCustomInfoFactory`, otherwise nothing will happen.

### ExplosionEffect
`String`  
The name of the effect that plays when the asteroid is destroyed. The name is case sensitive. It cannot be empty, or the game will crash when destroying the asteroid.

### Report Spotting
`Bool`  
`True` makes the spotter to report about nearby asteroinds. The report speech can't be changed, and will always be the default asteroid speech.

## BlackHoleCustomInfoFactory

### Magnitude
`Float`  
The higher the value is, the harder the black hole pulls the objects in. An object with a mass higher than the magnitude won't be pulled in.  
Negative values work : a ship will be repeled from the black hole if the magnitude is negative.

### Radius
`Float`  
The radius of the area from which objects are pulled to the center of the black hole. The "destruction" area's radius is `Radius / 4`.  
Negative radius doesn't really work, the black hole is still physicially and visually there, but doesn't do anything (and the visual effect is a glitch a little bit)

### VortexEffectName
`String`  
The name of the effect used by the black hole. It's case sensitive, and cannot be empty, or the game will crash.

### AmbientSoundMaxDistance
`Float`  
The distance from which you hear the black hole sound.

### AmbientSoundName
The filename of the sound in `Sound/Dialogue` (yes it's a dialogue) used by the black hole. It is not case sensitive. Leave it empty for no sound.

## BulletCustomInfoFactory

### HitEffect
`String`  
The name of the effect that plays when the bullet hit its target. The effect name is case sensitive, and cannot be empty.

### BulletEffect
`String`  
The name of the effect used on the bullet. The effect name is case sensitive, and cannot be empty.

### Damage HitPoints
`Int`  
The hit points of the bullet. It's only really used when the bullet is actually attackable.

### Decal Damage Size
`String`  
The size of the damage texture appearing after a bullet hit. The string must be one the following value :  
`'Small'`, `'Medium'`, `'Large'`

### "Material" DamagePotential

A `DamagePotential` indicates the damages a bullet can do, as well as fire and critical damage chance, on a specific material. The properties are the same for every material. `BulletCustomInfoFactory` has a `DamagePotential` for every single material : `Hull Wood`, `Hull ReInforced Wood`, `Hull Iron`, `Sail Cloth`, `Wall Stone` and `Dragon Scale`. Asteroids use the `Wall Stone` material for damages (it's not specified directly, but it makes sense).   
The `DamagePotential` properties are below.  


### Chance of Critical Damage
`Float`  
A probability, between 0 and 1. The game still runs fine if the value goes above or below the limit, but it's only logical to no do that.

### Chance of Fire
`Float`  
A probability, between 0 and 1. The game still runs fine if the value goes above or below the limit, but it's only logical to no do that.

### Initial Fire Strength
`Float`  
The hitpoints removed by the fire after the 1st tick of damage. The damage is doubled every 6 seconds.  
The damage can be negative, and the fire will heal the part on fire, restoring its hit points. It is not capped by the max hit points of the part on fire. However, it is capped by the `Int` limit of 2147483647. Heal over this amount and the part will be destroyed.

### Damage Lower Bound
`Float`  
The lowest damage the bullet can do.  
The damage can be negative. If negative, the bullet will heal the part hit, restoring its hit points. It is not capped by the max hit points of the part. However, it is capped by the `Int` limit of 2147483647. Heal over this amount and the part will be destroyed.

### Damage Upper Bound
`Float`  
The highest damage the bullet can do.  
The damage can be negative. If negative, the bullet will heal the part hit, restoring its hit points. It is not capped by the max hit points of the part. However, it is capped by the `Int` limit of 2147483647. Heal over this amount and the part will be destroyed.

### Impact Sound Max Distance
`Float`  
Can technically be negative, but it wouldn't make sense, don't you think ?

### Impact Sound Volume
`Float`  
Can technically be negative, but it wouldn't make sense, don't you think ?

### Travel Sound Max Distance
`Float`  
Can technically be negative, but it wouldn't make sense, don't you think ?

### Travel Sound Volume
`Float`  
Can technically be negative, but it wouldn't make sense, don't you think ?

### RicochetSound: "Material"
There is a ricochet sound for every single material : `Hull Wood`, `Hull ReInforced Wood`, `Hull Iron`, `Sail Cloth`, `Wall Stone` and `Dragon Scale`. The sound file is located in `Sound/SoundEffects` by default.  
Asteroids use the `Wall Stone` material for the ricochet sound (it's not specified directly, but it makes sense).  
The sound name is not case sensitive, and can be an empty string.

### ImpactSoundsHull "Material"
There are up to 5 different sound playing on bullet impact for every single material : `Hull Wood`, `Hull ReInforced Wood`, `Hull Iron`, `Sail Cloth`, `Wall Stone` and `Dragon Scale`. A sound . The sound file is located in `Sound/SoundEffects` by default.  
Asteroids use the `Wall Stone` material for the impact sound (it's not specified directly, but it makes sense).  
The sound name is not case sensitive, and can be an empty string.

### Travel Sound
`String`  
The sound of the bullet when traveling. The sound name is not case sensitive, and can be an empty string.

### Lifetime
`Float`  
The time before the bullet disappear. Negative values have the same effect as 0 (the bullet instantly disappear).

## CrewCustomInfoFactory

### Crew Race
`String`  
The value needs to be one of the following :  
`'Navy'`, `'Pirate'`, `'Procyon'`

Anything else will probably make your crew member invisible.

### Point Value
`Int`  
The victory point price of the crew member.

### Crew Name String ID
`String`  
The name of the crew member. It needs to be a defined string in the headers and has a translated text in the strings `.txt` you are using.  
The value is case sensitive, and cannot be empty.

### "SkillName" Skill Active
`Bool`  
`True` makes the skill usable in the game. Any other value disables the skill.

### "SkillName" Skill Ability Value
`Int`  
The value of the skill. The limit is **not** 10. For exemple, you can make a ship absurdly fast by having the `Engineering Skill Ability Value` set to 100.

### Talking Head Texture
`String`  
The texture used by the crew member. It needs to be defined in the hud file (`hud.hdt` by default).  
The value is case sensitive, and cannot be empty.

### Species
`String`  
`Species` changes the dialogue used by the crew member. The value can be one of the following :  
`Arcturian`, `Aquanog`, `Zirrelian`, `BEN`, `Canid`, `BUB`, `Geeorie`, `Densadron`, `Felinid`, `Human_Male`, `Human_Female`, `Cragorian`, `Macriki`, `Mantavor`, `Optoc`, `Procyon`, `Tuskrus`, `WAR_BOT`  
The value is case sensitive, and if it's not a valid specie, you won't be able to slot the crew member anywhere.

## DragonCustomInfoFactory

### Selected Indicator Percentage Of Radius
`Float`  
What it does is a mystery for now.

### Distance to Start Sphere Picking
`Float`  
What it does is a mystery for now.

### ShortestTimeBetweenSounds
`Float`  
The shortest time, in second, between sounds. Negative value acts like 0.

### LongestTimeBetweenSounds
`Float`  
The shortest time, in second, between sounds. Negative value acts like 0.

### Sound_0-9
`String`  
There are 9 sounds that can be played. Each value is the filename of a sound located in the SoundEffects folder (`Sound/SoundEffects` by default). The sound selection is random.  
Each value is not case sensitive. Leave a value empty for no sound.

### Report spotting
`Bool`  
Doesn't work. The dragon dialogue will always play no matter what.

### Report type
`String`  
Doesn't work. The dragon dialogue will always play no matter what.

### Sound Distance
`Float`  
The distance from which you can hear the sound.

## EnergyNetCustomInfoFactory
It has all the properties of `BulletCustomInfoFactory`, and 2 additional properties.

### Duration
`Float`  
The duration of the energy net effect, in second. Negative values act the same as 0.

### PercentageOfEnergyDissipated
`Float`  
A value between 0 and 1. The formula is probably `Energy = Energy - Energy * PercentageOfEnergyDissipated`. A value higher than 1 makes the ship go backward, then forward again after a second hit. A negative value makes the ship go faster.

## EtheriumCurrentCustomInfoFactory

### Magnitude
`Float`  
The strength of the current.

### Radius
`Float`  
The length of the current.

## GrapplingHarpoonCustomInfoFactory
It has all the properties of `BulletCustomInfoFactory`. Nothing more, nothing less.

## GravChargeCustomInfoFactory
It has all the properties of `BulletCustomInfoFactory`, and 3 additional properties.

### Magnitude
`Float`  
The higher the value is, the harder the garvital charge pulls the objects in. An object with a mass higher than the magnitude won't be pulled in.  
Negative values work : a ship will be repeled from the gravital charge if the magnitude is negative.

### Radius
`Float`  
The radius of the effect area. Negative value doesn't do anything, it acts like 0.