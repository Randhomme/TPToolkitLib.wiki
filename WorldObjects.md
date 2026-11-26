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
`Bool` is a boolean, with a value equal to `True` or `False`. And apparently, any value other than `True` counts as `False`.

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

- **Default SightRange**  `Float`  
The value defines how far it sees.

## GunAI

- **Is Lobbing Gun**  `Bool`  
`True` makes the gun usable as a lobbing gun (click on the gun icon, then on the etherium). Works better with `BulletAffectedByGravity` set to `True` in `GunCustomInfoFactory`.

- **Is MineLaying Gun**  `Bool`  
`True` makes it work like a starmine (click on the gun icon to launch). The gun will not rotate anymore. It doesn't really do anything else.

- **Is TorpedoLauncher Gun**  `Bool`  
`True` makes it work like a torpedo launcher. The gun only rotates horizontally, the reloading time starts as soon as the gun starts firing, and the gun will not be able to target some enemies, like dragons and islands.

- **Is PointDefense Gun**  `Bool`  
`True` makes the gun target close enemy projectiles (torpedos, mines). The gun will not respond to your commands anymore. It's not very useful with guns firing bullets that don't do anything to projectiles tho.

## IslandAI

- **Default SightRange**  `Float`  
The value defines how far it sees.

## MineAI

- **Default SightRange**  `Float`  
The value defines how far it sees.

## ShipAI

- **Default SightRange**  `Float`  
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

- **Distant**  `Bool`  
`True` makes the object's visual to be in the background. The object stays on the world map but looks far.

- **Mesh Scene Name**  `String`  
The name of the mesh scene used.  
The name is not case sensitive, and cannot be empty.  
You can use `'NONE'` to not use any mesh scene, but it might require a little bit of change to the other definitions, otherwise the game will crash.

- **Render Effect**  `String`  
The file name of the render effect used (in `RenderEffects` folder by default). This can change the visual aspect of the object.  
The value is case sensitive, and cannot be empty.

- **Visible**  `Bool`  
`True` makes the object visible.

- **Mesh Attribute Manager**  
The mesh attribute manager is responsible of the association between mesh scene elements (nodes and meshes specifically) and their functionnalities in the game. The mesh attribute manager is a list of `MeshAttributes`.

    - **MeshAttributes - Size**  `Int`  
    The number of `MeshAttributes` in the mesh attribute manager.  
    Negative values crash the game.

    - **MeshAttributes - Element**

        - **MeshName**  `String`  
        The name of the mesh scene element (node or mesh). It should be defined in the mesh scene.  
        The value is case sensitive and cannot be empty.

        - **MeshAttribute - Size**  `Int`  
        The number of `MeshAttribute` in the `MeshAttributes` element.  
        Negative values crash the game.

        - **MeshAttribute - Element**

            - **AttributeName**  `String`  
            The value must be one of the following string : `'BoardingEffectPoint'`, `'CloakingEffectPoint'`, `'DamageSection'`, `'DockPoint'`, `'EnginePortPlacement'`, `'FlagAttachmentPoint'`, `'FullyCloakedEffectPoint'`, `'GunMuzzlePlacement'`, `'GunPlacement'`, `'GunVerticalPivotPlacement'`, `'MeshHitPoints'`, `'PlayEffect'`, `'TorpedoHomingPoint'`, `'ToweePoint'`, `'TowerPoint'`, `'VolcanoSmoke'`, `'WakePlacement'`  
            The value is case sensitive and cannot be empty.

            - **DescriptorName**  `String`  
            A string to describe the node / mesh. It should normally be equal to the `DescriptorName` of the corresponding `MeshAttribute` in the mesh scene.  
            The value can be an empty string.

            - **AssociationName**  `String`  
            The association value is different for each value of `AttributeName`.  

                - **BoardingEffectPoint**  
                Value : `''`

                - **CloakingEffectPoint**  
                Value : `''`

                - **DamageSection**  
                Value : `'vitalToShip=[a],vitalToMaxVelocity=[b],vitalToManeuverability=[c],vitalToMission=[d],swappable=[e],material=[f],hitpoints=[g],vitalSectionCoreDamagePercent=[h],criticals=[i],adjacent=[j],debrisMeshScene=[k],debrisFx=[l],destructFx=[m]'`  
                Use `DamageSection` on meshes only.  
                The properties are listed below. You can put the properties in the value in any order you want.
                
                    1. **vitalToShip**  `Bool`  
                    `1` for true, anything else for false.  
                    The value determines if the core takes damage when this part is hit after being destroyed. An object with no vital part is impossible to destroy.  
                    The value can be omitted (will be set to `0` by default).

                    2. **vitalToMaxVelocity**  `Bool`  
                    `1` for true, anything else for false.  
                    The value determines if the max velocity of the object is reduced when this part is destroyed. The reduction depends on how many parts have `vitalToMaxVelocity=1` (around `100/x`% with `x` $\neq$ `0`).  
                    The value can be omitted (will be set to `0` by default).

                    3. **vitalToManeuverability**  `Bool`  
                    `1` for true, anything else for false.  
                    The value determines if the object's maneuvrability will be reduced when this part is destroyed. The reduction depends on how many parts have `vitalToManeuverability=1` (around `100/x`% with `x` $\neq$ `0`).  
                    The value can be omitted (will be set to `0` by default).
                    
                    4. **vitalToMission**  `Bool`  
                    `1` for true, anything else for false.  
                    This doesn't really do anything, it's mostly use as a flag for maps (used to determine if a base is destroyed for exemple).  
                    The value can be omitted (will be set to `0` by default).

                    5. **swappable**  `Bool`  
                    `1` for true, anything else for false.  
                    The value determines if the mesh is swapped by the damage mesh when being destroyed. When the part is swapped, an explosion effect is played.  
                    The value can be omitted (will be set to `0` by default).

                    6. **material**  `String`  
                    A non quoted string, used to determine which material is used for the part.  The value needs to be one of the following : `Hull Wood`, `Dragon Scale`, `Hull ReInforced Wood`, `Wall Stone`, `Sail Cloth`, `Hull Iron`.  
                    If the value is omitted, the material will be set to `Damage Upper Bound: Dragon`, causing the game to crash when firing on this part.

                    7. **hitpoints**  `Int`  
                    The hit points of the part. The part is destroyed when it reaches `0` from taking positive damages.

                    8. **vitalSectionCoreDamagePercent**  `Int`  
                    Sets the percentage of damage taken by the core when this part is hit after being destroyed.  
                    Negative values act the same as `0`.  
                    The value can be omitted (will be set to `0` by default).

                    9. **criticals**  `String`  
                    Sets the critical systems of this part. How it is used in the game is still unsure.  
                    The value is a non quoted string with all the critical systems, separated by a `+`. Each critical system must be one of the following non quoted string : `Cargo Hold`, `Power Transformer Guns`, `Power Transformer Engines`, `Rudder Linkage`, `Spotter Equitment`, `MaxVelocity`, `Munnitions`, `Lower Deck Guns`, `Cloaking Generator`.  
                    Each critical system name is case sensitive, and if one of them is invalid, it will be replaced by `vitalToShip`, causing the game to crash at some point.  
                    The value can be omitted, resulting in no critical system.

                    10. **adjacent**  `String`  
                    Sets the adjacent parts from the current part. When the part is destroyed, each adjacent part will take 40% of damage (based on their own material). A part can technically be adjacent of itself, but it doesn't do anything since the hit points will be stuck at 0.  
                    The value is a non quoted string with all the adjacent meshes name separated by a `+`. Each mesh name is case sensitive. If an adjacent part is not a valid mesh, it will be ignored.  
                    The value can be omitted, resulting in no adjacent part.

                    11. **debrisMeshScene**  `String`  
                    Sets the mesh scene used as a debris, when the part is destroyed. The way the debris part floats (or sink) depends on the part's material (`Sail Cloth` makes it float, `Hull Wood` makes it sink for exemple).  
                    The value is not case sensitive, but needs to be a valid mesh scene. If the value is set, the part needs a valid `debrisFx` effect.  
                    The value can be omitted, resulting in no debris mesh scene at all.

                    12. **debrisFx**  `String`  
                    Sets an effect to play on the `debrisMeshScene`. The effect will follow the position of the falling mesh scene.  
                    The value is case sensitive, and needs to be a valid effect.  
                    The value can be omitted only if there is no `debrisMeshScene`, resulting in no effect at all.

                    13. **destructFx**  
                    The value is an object in the following format : `{ Effect Time Value ( X Y Z ) }`.  
                    `Time` is the value, in second, when the part explodes. The time should be equal (or close from below) to the animation time defined in the mesh scene.  
                    `Value` doesn't seem to do anything, but it's always `Time + 0.2`.  
                    `( X Y Z )` is the position of the effect (position is Y up Z forward).  
                    The value can be omitted.

                - **DockPoint**  
                Value : `'Animation'`  
                The value can be an animation name from the mesh scene. The animation will play when docking at this specific dock point.  
                The object needs to be an island for the animation to play.  
                The value is case sensitive and can be empty (no animation will be played).

                - **EnginePortPlacement**  
                Value : `'EffectName'`  
                The value is the name of the effect used as an engine.  
                The value is case sensitive, and cannot be empty.

                - **FlagAttachmentPoint**  
                Value `''`

                - **FullyCloakedEffectPoint**  
                Value : `''`

                - **GunMuzzlePlacement**  
                Value : `''`

                - **GunPlacement**  
                Value : `'GunName,Rotation,Bank'`

                    - **GunName**  `String`  
                    The value is a non quoted string. It's the type of the world object, used as a gun.  
                    The value is case sensitive, and cannot be empty.

                    - **Rotation**  `Int`  
                    The amplitude, in degree, of the gun's rotation (starts from the original angle of the gun).  
                    The value can be negative, but it will make the gun glitch a little bit.  
                    The value cannot be omitted.

                    - **Bank**  `String`  
                    The value is a non quoted string, with the format `Bank` followed by a number (`Bank12` for exemple).  
                    The number should be between `0` and `79`. Lower than 0 or higher than 79 might work, but will be placed in a corner.  
                    The bank cannot be omitted. 

                - **GunVerticalPivotPlacement**  
                Value : `''`

                - **MeshHitPoints**  
                Value : `'WorldObject'`  
                This value doesn't seem to do anything, but some vanilla world objects use it.

                - **PlayEffect**  
                Value : `'EffectName'`  
                The value is the name of the effect played.  
                The value is case sensitive and cannot be empty.

                - **TorpedoHomingPoint**  
                Value : `''`

                - **ToweePoint**  
                Value : `''`

                - **TowerPoint**  
                Value : `''`

                - **VolcanoSmoke**  
                Value : `''`

                - **WakePlacement**  
                Value : `'EffectName'`  
                The value is the name of the effect used as wake.  
                The value is case sensitive and cannot be empty.


# PHYSICSDEFINITION
This section lists all the factories available for the `PHYSICSDEFINITION`, and their properties (name, type, value).

## DragonPhysics

- **CenterOfMass**  `Vector3`  
The center of mass of the object. It's best to leave it to `( 0.000000, 0.000000, 0.000000 )`, otherwise the object will drift following the vector direction.

- **Mass**  `Float`  
The mass of the object. The heavier the object is, the more time it takes to accelerate and slow down.  
`0` makes the game crash, negative values make the object go super fast but in reverse, ultimately going out of bound. It's better to have a positive mass.

- **MaxThrust**  `Float`  
The acceleration of the object.  
Negative values work. It makes the object's speed increase a lot, but in reverse. Set `MaxSpeed` to a negative value to have an object go backward at normal speed.

- **MaxSpeed**  `Float`  
The maximum speed of the object.  
Negative values work. It makes the object's speed increase a lot. Set `MaxThrust` to a negative value to have an object go backward at normal speed.

- **RotationalFriction**  `Float`  
Reduce the value to increase the object's turning ability, at the cost of not being able to go straight line anymore (the object will zig zag the lower the value is). `0` and negative values will make the object spin forever.  
On vanilla objects, the value is always 20. The turning ability is modified using `MaxAngularAcceleration` instead of `RotationalFriction`.

- **MaxAngularAcceleration**  `Float`  
Increase the value to improve the turning ability of an object.  
`0` prevents the object from turning, negative values make the object turn the opposite direction.

## MinePhysics

- **CenterOfMass**  `Vector3`  
The center of mass of the object. It's best to leave it to `( 0.000000, 0.000000, 0.000000 )`, otherwise the object will drift following the vector direction. The mine will visually stay still, but it will actually be gone (until it leaves the map for good).

- **Mass**  `Float`  
The mass of the object. It doesn't have any effect on the mine acceleration and damage.  
The value can be negative or even equals to `0`.

- **Maximum speed**  `Float`  
The maximum speed the mine can reach when chasing a ship.  
Negative values do the same as `0`.

## ProjectilePhysics

- **CenterOfMass**  `Vector3`  
The center of mass of the object. It's best to leave it to `( 0.000000, 0.000000, 0.000000 )`, otherwise the object will drift following the vector direction.

- **Mass**  `Float`  
The mass doesn't seem to change anything to the bullet.

## ShipDemo

- **CenterOfMass**  `Vector3`  
The center of mass of the object. It's best to leave it to `( 0.000000, 0.000000, 0.000000 )`, otherwise the object will drift following the vector direction.

- **Mass**  `Float`  
The mass of the object. The heavier the object is, the more time it takes to accelerate and slow down, and the more damage it will do on collisions.  
`0` makes the game crash, negative values make the object go super fast but in reverse, ultimately going out of bound. It's better to have a positive mass.

- **MaxThrust**  `Float`  
The acceleration of the object.  
Negative values work. It makes the object's speed increase a lot, but in reverse. Set `MaxSpeed` to a negative value to have an object go backward at normal speed.

- **MaxSpeed**  `Float`  
The maximum speed of the object.  
Negative values work. It makes the object's speed increase a lot. Set `MaxThrust` to a negative value to have an object go backward at normal speed.

- **RotationalFriction**  `Float`  
Reduce the value to increase the object's turning ability, at the cost of not being able to go straight line anymore (the object will zig zag the lower the value is). `0` and negative values will make the object spin forever.  
On vanilla objects, the value is always 20. The turning ability is modified using `MaxAngularAcceleration` instead of `RotationalFriction`.

- **MaxAngularAcceleration**  `Float`  
Increase the value to improve the turning ability of an object.  
`0` prevents the object from turning, negative values make the object turn the opposite direction.

## SpaceObjectPhysics

- **CenterOfMass**  `Vector3`  
The center of mass of the object. It's best to leave it to `( 0.000000, 0.000000, 0.000000 )`, otherwise the object will drift following the vector direction.

- **Mass**  `Float`  
The heavier the object is, the more time it takes to accelerate, and the more damage it will do on collisions.

- **Acceleration**  `Float`  
This doesn't seem to do anything.

## TorpedoPhysics

- **CenterOfMass**  `Vector3`  
The center of mass of the object. It's best to leave it to `( 0.000000, 0.000000, 0.000000 )`, otherwise the object will drift following the vector direction.

- **Mass**  `Float`  
The mass of the object. The heavier the object is, the more time it takes to accelerate and slow down.  
`0` makes the torpedo disappear instantly, negative values make it go backward at high speed.

- **MaxThrust**  `Float`  
The acceleration of the object.  
Negative values work. It makes the object's speed increase a lot, but in reverse. Set `MaxSpeed` to a negative value to have an object go backward at normal speed (the torpedo won't be able to follow the target).

- **MaxSpeed**  `Float`  
The maximum speed of the object.  
Negative values work. It makes the object's speed increase a lot. Set `MaxThrust` to a negative value to have an object go backward at normal speed (the torpedo won't be able to follow the target).

- **RotationalFriction**  `Float`  
Reduce the value to increase the object's turning ability, at the cost of not being able to go straight line anymore (the object will zig zag the lower the value is). `0` and negative values will make the object spin forever.  
On vanilla objects, the value is always 20. The turning ability is modified using `MaxAngularAcceleration` instead of `RotationalFriction`.

- **MaxAngularAcceleration**  `Float`  
Increase the value to improve the turning ability of an object.  
`0` prevents the object from turning, negative values make the object turn the opposite direction (making the torpedo lose sight of the target pretty quickly).

## WhalePhysics

- **CenterOfMass**  `Vector3`  
The center of mass of the object. It's best to leave it to `( 0.000000, 0.000000, 0.000000 )`, otherwise the object will drift following the vector direction.

- **Mass**  `Float`  
The mass of the object.  
`0` makes the game crash, negative values make the object go super fast but in reverse, ultimately going out of bound. It's better to have a positive mass.

- **MaxThrust**  `Float`  
The acceleration of the object.  
Negative values work. It makes the object's speed increase a lot, but in reverse. Set `MaxSpeed` to a negative value to have an object go backward at normal speed. The velocity needs to be negative in the map file too.

- **MaxSpeed**  `Float`  
The maximum speed of the object.  
Negative values work. It makes the object's speed increase a lot. Set `MaxThrust` to a negative value to have an object go backward at normal speed. The velocity needs to be negative in the map file too.

- **RotationalFriction**  `Float`  
Reduce the value to increase the object's turning ability, at the cost of not being able to go straight line anymore (the object will zig zag the lower the value is). `0` and negative values will make the object spin forever.  
On vanilla objects, the value is always 20. The turning ability is modified using `MaxAngularAcceleration` instead of `RotationalFriction`.

- **MaxAngularAcceleration**  `Float`  
Increase the value to improve the turning ability of an object.  
`0` prevents the object from turning, negative values make the object turn the opposite direction.

- **Max Dive Pitch**  `Float`  
The value controls the pitch when the object is on the diving phase.
If the value is too high, the object will eventually spin on itself.

- **Max Climb Pitch**  `Float`  
The value controls the pitch when the object is on the climbing phase.
If the value is too high, the object will eventually spin on itself.

- **Dive Time**  `Float`  
The time spent diving. It takes an equal amount of time to climb back.  
Negative values act the same as `0` : no diving at all.

# COLLISIONDEFINITION
This section lists all the factories available for the `COLLISIONDEFINITION`, and their properties (name, type, value).

## BoundingRenderEntity

- **DetectionType**  `String`  
The value cannot be empty and needs to be one of the following string :  
`'BoundingRenderEntity'`, `'Null'`, `'OBBTree'`, `'Defensive WeaponFire'`, `'Attackable WeaponFire'`

- **ResponseType**  `String`  
The value cannot be empty and needs to be one of the following string :  
`'Static Object'`, `'Ship'`, `'Null'`, `'Space Object'`, `'Asteroid'`, `'Bullet'`, `'Defensive WeaponFire'`, `'Attackable WeaponFire'`

- **User defined sphere size**  `Bool`  
`True` make it possible to define a sphere as collision, using a position and a radius.

- **LocalPosition**  `Vector3`  
The position x y z of the user defined sphere. This property exists only if `User defined sphere size` is set to `True`.

- **Radius**  `Float`  
The radius of the user defined sphere. This property exists only if `User defined sphere size` is set to `True`. It doesn't really make sense to have a negative value, but it's still technically allowed (the resulting sphere might be weird).

- **UserDefinedBoundingBoxExtents**  `Bool`  
`True` make it possible to define a bounding box as collision, using 2 `Vector3`.

- **MinExtents**  `Vector3`  
The first vector defining the custom bounding box. This property exists only if `UserDefinedBoundingBoxExtents` is set to `True`.

- **MaxExtents**  `Vector3`  
The second vector defining the custom bounding box. This property exists only if `UserDefinedBoundingBoxExtents` is set to `True`.

## BoundingSphere

- **DetectionType**  `String`  
The value cannot be empty and needs to be one of the following string :  
`'BoundingRenderEntity'`, `'Null'`, `'OBBTree'`, `'Defensive WeaponFire'`, `'Attackable WeaponFire'`

- **ResponseType**  `String`  
The value cannot be empty and needs to be one of the following string :  
`'Static Object'`, `'Ship'`, `'Null'`, `'Space Object'`, `'Asteroid'`, `'Bullet'`, `'Defensive WeaponFire'`, `'Attackable WeaponFire'`

- **User defined sphere size**  `Bool`  
`True` make it possible to define a sphere as collision, using a position and a radius.

- **LocalPosition**  `Vector3`  
The position x y z of the user defined sphere. This property exists only if `User defined sphere size` is set to `True`.

- **Radius**  `Float`  
The radius of the user defined sphere. This property exists only if `User defined sphere size` is set to `True`. It doesn't really make sense to have a negative value, but it's still technically allowed (the resulting sphere might be weird).

## Point

- **DetectionType**  `String`  
The value cannot be empty and needs to be one of the following string :  
`'BoundingRenderEntity'`, `'Null'`, `'OBBTree'`, `'Defensive WeaponFire'`, `'Attackable WeaponFire'`

- **ResponseType**  `String`  
The value cannot be empty and needs to be one of the following string :  
`'Static Object'`, `'Ship'`, `'Null'`, `'Space Object'`, `'Asteroid'`, `'Bullet'`, `'Defensive WeaponFire'`, `'Attackable WeaponFire'`

# CUSTOMINFODEFINITION
This section lists all the factories available for the `CUSTOMINFODEFINITION`, and their properties (name, type, value).

## AsteroidCustomInfoFactory

- **Max Hit Points**  `Int`  
The hit points of the asteroid before being destroyed. Negative value works.  
The asteroid is only destroyed when reaching 0 hit points while taking positive damage.

- **WorldObject To Create Upon Death 0-9**  `String`  
A `WorldObject` type, or an empty string. It's case sensitive. The specified `WorldObject` needs `CUSTOMINFODEFINITION` to be `AsteroidCustomInfoFactory`, otherwise nothing will happen.

- **ExplosionEffect**  `String`  
The name of the effect that plays when the asteroid is destroyed. The name is case sensitive. It cannot be empty, or the game will crash when destroying the asteroid.

- **Report Spotting**  `Bool`  
`True` makes the spotter to report about nearby asteroinds. The report speech can't be changed, and will always be the default asteroid speech.

## BlackHoleCustomInfoFactory

- **Magnitude**  `Float`  
The higher the value is, the harder the black hole pulls the objects in. An object with a mass higher than the magnitude won't be pulled in.  
Negative values work : a ship will be repeled from the black hole if the magnitude is negative.

- **Radius**  `Float`  
The radius of the area from which objects are pulled to the center of the black hole. The "destruction" area's radius is `Radius / 4`.  
Negative radius doesn't really work, the black hole is still physicially and visually there, but doesn't do anything (and the visual effect is glitched a little bit)

- **VortexEffectName**  `String`  
The name of the effect used by the black hole. It's case sensitive, and cannot be empty, or the game will crash.

- **AmbientSoundMaxDistance**  `Float`  
The distance from which you hear the black hole sound.  
Negative values are allowed, but act the same as `0`.

- **AmbientSoundName**  `String`  
The filename of the sound in `Sound/Dialogue` (yes it's a dialogue) used by the black hole. It is not case sensitive. Leave it empty for no sound.

## BulletCustomInfoFactory

- **HitEffect**  `String`  
The name of the effect that plays when the bullet hit its target. The effect name is case sensitive, and cannot be empty.

- **BulletEffect**  `String`  
The name of the effect used on the bullet. The effect name is case sensitive, and cannot be empty.

- **Damage HitPoints**  `Int`  
The hit points of the bullet. It's only really used when the bullet is actually attackable.

- **Decal Damage Size**  `String`  
The size of the damage texture appearing after a bullet hit. The string must be one the following value :  
`'Small'`, `'Medium'`, `'Large'`

- **"Material" DamagePotential**  
A `DamagePotential` indicates the damages a bullet can do, as well as fire and critical damage chance. A `DamagePotential` has properties for every single material : `Hull Wood`, `Hull ReInforced Wood`, `Hull Iron`, `Sail Cloth`, `Wall Stone` and `Dragon Scale`. Asteroids use the `Wall Stone` material for damages (it's not specified directly, but it makes sense).   
The `DamagePotential` properties are below.

    - **Chance of Critical Damage**  `Float`  
    A probability, between 0 and 1. The game runs fine if the value goes above or below the limit, but it's only logical to no do that.

    - **Chance of Fire**  `Float`  
    A probability, between 0 and 1. The game runs fine if the value goes above or below the limit, but it's only logical to no do that.

    - **Initial Fire Strength**  `Float`  
    The hitpoints removed by the fire after the 1st tick of damage. The damage is doubled every 6 seconds.  
    The damage can be negative, and the fire will heal the part on fire, restoring its hit points. It is not capped by the max hit points of the part on fire. However, it is capped by the `Int` limit of 2147483647. Heal over this amount and the part will be destroyed.

    - **Damage Lower Bound**  `Float`  
    The lowest damage the bullet can do.  
    The damage can be negative. If negative, the bullet will heal the part hit, restoring its hit points. It is not capped by the max hit points of the part. However, it is capped by the `Int` limit of 2147483647. Heal over this amount and the part will be destroyed.

    - **Damage Upper Bound**  `Float`  
    The highest damage the bullet can do.  
    The damage can be negative. If negative, the bullet will heal the part hit, restoring its hit points. It is not capped by the max hit points of the part. However, it is capped by the `Int` limit of 2147483647. Heal over this amount and the part will be destroyed.

- **Impact Sound Max Distance**  `Float`  
Can technically be negative, but it wouldn't make sense, don't you think ?

- **Impact Sound Volume**  `Float`  
Can technically be negative, but it wouldn't make sense, don't you think ?

- **Travel Sound Max Distance**  `Float`  
Can technically be negative, but it wouldn't make sense, don't you think ?

- **Travel Sound Volume**  `Float`  
Can technically be negative, but it wouldn't make sense, don't you think ?

- **RicochetSound: "Material"**  `String`  
There is a ricochet sound for every single material : `Hull Wood`, `Hull ReInforced Wood`, `Hull Iron`, `Sail Cloth`, `Wall Stone` and `Dragon Scale`. The sound file is located in the sound effects folder (`Sound/SoundEffects` by default).  
Asteroids use the `Wall Stone` material for the ricochet sound (it's not specified directly, but it makes sense).  
The sound name is not case sensitive, and can be an empty string.

- **ImpactSounds "Material"**  `String`  
There are up to 5 different sound playing on bullet impact for every single material : `Hull Wood`, `Hull ReInforced Wood`, `Hull Iron`, `Sail Cloth`, `Wall Stone` and `Dragon Scale`. A sound . The sound file is located in the sound effects folder (`Sound/SoundEffects` by default).  
Asteroids use the `Wall Stone` material for the impact sound (it's not specified directly, but it makes sense).  
The sound name is not case sensitive, and can be an empty string.

- **Travel Sound**  `String`  
The file name of the sound used when the bullet is traveling. The sound file is located in the sound effects folder (`Sound/SoundEffects` by default).  
The sound name is not case sensitive, and can be an empty string.

- **Lifetime**  `Float`  
The time before the bullet disappear.  
Negative values have the same effect as 0 (the bullet instantly disappear).  
The value can be omitted, resulting in a infinite bullet lifetime.

## CrewCustomInfoFactory

- **Crew Race**  `String`  
The value needs to be one of the following :  
`'Navy'`, `'Pirate'`, `'Procyon'`

Anything else will probably make your crew member invisible.

- **Point Value**  `Int`  
The victory point price of the crew member.  
Negative values work, it will give you back victory points.

- **Crew Name String ID**  `String`  
The name of the crew member. It needs to be a defined string in the headers and has a translated text in the strings `.txt` you are using.  
The value is case sensitive, and cannot be empty.

- **"SkillName" Skill Active**  `Bool`  
`True` makes the skill usable in the game. Any other value disables the skill.

- **"SkillName" Skill Ability Value**  `Int`  
The value of the skill. The limit is **not** 10. For exemple, you can make a ship absurdly fast by having the `Engineering Skill Ability Value` set to 100.  
Negative values work (you can make a Torpedo ship go backward with `Engineering Skill Ability Value` set to -100).

- **Talking Head Texture**  `String`  
The texture used by the crew member. It needs to be defined in the hud file (`hud.hdt` by default).  
The value is case sensitive, and cannot be empty.

- **Species**  `String`  
`Species` changes the dialogue used by the crew member. The value can be one of the following :  
`Arcturian`, `Aquanog`, `Zirrelian`, `BEN`, `Canid`, `BUB`, `Geeorie`, `Densadron`, `Felinid`, `Human_Male`, `Human_Female`, `Cragorian`, `Macriki`, `Mantavor`, `Optoc`, `Procyon`, `Tuskrus`, `WAR_BOT`  
The value is case sensitive, and if it's not a valid specie, you won't be able to slot the crew member anywhere.

## DragonCustomInfoFactory

- **Selected Indicator Percentage Of Radius**  `Float`  
At a certain distance, the game draws a picking sphere around the object, to make it easier to target with the mouse. This value defines the percentage of the sphere radius used to actually target the object.  
Negative values work the same as positive values. `0` is the same as targeting the meshes hitbox.

- **Distance to Start Sphere Picking**  `Float`  
The distance from which the picking sphere is active. When the distance from the object is closer than this value, the sails of the object becomes semi transparent if needed.  
Negative values work, but you can't techically be closer to the object than `0`.

- **ShortestTimeBetweenSounds**  `Float`  
The shortest time, in second, between sounds. Negative value acts like 0.

- **LongestTimeBetweenSounds**  `Float`  
The shortest time, in second, between sounds. Negative value acts like 0.

- **Sound_0-9**  `String`  
There are 9 sounds that can be played. Each value is the filename of a sound located in the SoundEffects folder (`Sound/SoundEffects` by default). The sound selection is random.  
Each value is not case sensitive. Leave a value empty for no sound.

- **Report spotting**  `Bool`  
Doesn't work. The dragon dialogue will always play no matter what.

- **Report type**  `String`  
Doesn't work. The dragon dialogue will always play no matter what.

- **Sound Distance**  `Float`  
The distance from which you can hear the sound.  
Negative values are allowed, but act the same as `0`.

## EnergyNetCustomInfoFactory
It has all the properties of `BulletCustomInfoFactory`, and 2 additional properties.

- **Duration**  `Float`  
The duration of the energy net effect, in second. Negative values act the same as 0.

- **PercentageOfEnergyDissipated**  `Float`  
A value between 0 and 1. The formula is probably `Energy = Energy - Energy * PercentageOfEnergyDissipated`. A value higher than 1 makes the ship go backward, then forward again after a second hit. A negative value makes the ship go faster.

## EtheriumCurrentCustomInfoFactory

- **Magnitude**  `Float`  
The strength of the current.  
Negative values pull the objects in the opposite direction.

- **Radius**  `Float`  
The length of the current.  
Negative values act the same as 0.

## GrapplingHarpoonCustomInfoFactory
It has all the properties of `BulletCustomInfoFactory`. Nothing more, nothing less.

## GravChargeCustomInfoFactory
It has all the properties of `BulletCustomInfoFactory`, and 3 additional properties.

- **Magnitude**  `Float`  
The higher the value is, the harder the gravital charge pulls the objects in. An object with a mass higher than the magnitude won't be pulled in.  
Negative values work : a ship will be repeled from the gravital charge if the magnitude is negative.

- **Radius**  `Float`  
The radius of the effect area. Negative value doesn't do anything, it acts like 0.

- **Duration**  `Float`  
The duration of the grav charge effect.  
Negative values act the same as 0.

## GunCustomInfoFactory

- **BulletTypeName_Primary**  `String`  
It's a world object type, used as the primary bullet type. The value is case sensitive. This is the main bullet, and is used on the arms selection screen. Anything other than a valid bullet world object will crash the game on the arms selection screen.  
However, you can still set `BulletTypeName_Primary` to `'NoBulletType'` (or `''`) and set the `CurrentBulletTypeBeingUsed` to 1 in the `CustomInfoEntity` state of the gun, inside a map file, in order to use the secondary bullet type instead. This will only work for maps without an arms selection screen (historical or campaign).

- **BulletTypeName_Secondary**  `String`  
It's a world object type, used as the secondary bullet type. The value is case sensitive. There is currently no way to use this bullet type, except changing the `CurrentBulletTypeBeingUsed` to 1 in the `CustomInfoEntity` state of the gun, inside a map file.  
The default value is `'NoBulletType'`, but it can very well be `''`.

- **SoundName**  `String`  
The file name of the sound effect played when firing (in `Sound/SoundEffects` by default).  
The value is not case sensitive, and can be empty for no sound.

- **MuzzleFlashEffect**  `String`  
The effect name played when firing.  
The value is case sensitive and cannot be empty.

- **MuzzleSpeed**  `Float`  
The speed of the bullet fired.  
Negative values act the same as 0, the bullet doesn't move.

- **DuringBurstReloadTime**  `Float`  
The reload time between each burst, in second.  
Negative values act the same as 0.

- **BulletsPerBurst**  `Int`  
The number of shot fired per burst.  
If the value is equal to or lower than 0, the gun simply never fires.

- **TimeBetweenBursts**  `Float`  
The time in second between burts, often called the reloading time.  
`0` makes the reload instant. Negative values also make the reloading instant, except the gun is not reloading at all. The yellow bar next to the gun icon will stay empty, but it still fires.

- **CalculateAccuracyDeviationDuringBurst**  `Float`  
`True` makes the game calculate the accuracy deviation for each shot fired, even during burst.  
It's not very used by vanilla guns (only gattling gun), but it can make a nice random effect for multi shot guns like lancers (instead of having a bad accuracy deviation for the whole burst).

- **WeaponBar Icon Texture**  `String`  
The texture used on the bullet icon. It's an entry of the hud file (`hud.hdt`) by default.  
The value is case sensitive and cannot be empty.

- **VerticalRotationSpeed**  `Float`  
The speed the gun rotates, vertically.  
If the speed is negative, the gun will rotate in reverse.

- **HorizontalRotationSpeed**  `Float`  
The speed the gun rotates, horizontally.  
If the speed is negative, the gun will rotate in reverse.

- **VerticalMinAngle**  `Float`  
The min angle the gun can reach, in radian. The min angle sets how far "down" the gun can go.  
It is not recommended to go below `-PI / 4` (or `-1.570795`) since the gun will be limited by the horizontal angle, defined by the render entity.  
This value should be lower than `VerticalMaxAngle`.

- **VerticalMaxAngle**  `Float`  
The max angle the gun can reach, in radian. The max angle sets how far "up" the gun can go.  
It is not recommended to go above `PI / 4` (or `1.570795`) since the gun will be limited by the horizontal angle, defined by the render entity.  
This value should be higher than `VerticalMinAngle`.

- **LobAngle**  `Float`  
The angle of the gun when `Is Lobbing Gun` is set to `True`. If the value is negative, the gun will face down when firing.

- **MaximumRange_Range**  `Float`  
Think about 3 circles inside of each other : `EffectiveRange_Range` inside `LongRange_Range` inside `MaximumRange_Range`.  
`MaximumRange_Range` should be the biggest circle. Its value sets the distance from which the gun can start firing. The other ranges don't affect the maximum range.  
Negative values work the same as 0.

- **LongRange_Range**  `Float`  
Think about 3 circles inside of each other : `EffectiveRange_Range` inside `LongRange_Range` inside `MaximumRange_Range`.  
`LongRange_Range` should be the middle circle.  
If the value is bigger than `MaximumRange_Range`, the result will the same as if the value is equal to `MaximumRange_Range`.  
Negative values work the same as 0.

- **EffectiveRange_Range**  `Float`  
Think about 3 circles inside of each other : `EffectiveRange_Range` inside `LongRange_Range` inside `MaximumRange_Range`.  
`EffectiveRange_Range` should be the smallest circle.  
The value is not capped by `LongRange_Range`, but only by `MaximumRange_Range`.  
Negative values work the same as 0.

- **BulletAffectedByGravity**  `Bool`  
`True` makes the bullet fall.

- **MaximumRange_AccuracyDeviation**  `Float`  
The accuracy deviation when the gun is in the `MaximumRange_Range`.  
The higher the value is, the more deviation the gun will have. 0 makes it 100% accurate.  
Negative values seem to work the same as positive value (go further into the negative to lower accuracy).

- **LongRange_AccuracyDeviation**  `Float`  
The accuracy deviation when the gun is in the `LongRange_Range`.  
The higher the value is, the more deviation the gun will have. 0 makes it 100% accurate.  
Negative values seem to work the same as positive value (go further into the negative to lower accuracy).

- **EffectiveRange_AccuracyDeviation**  `Float`  
The accuracy deviation when the gun is in the `EffectiveRange_Range`.  
The higher the value is, the more deviation the gun will have. 0 makes it 100% accurate.  
Negative values seem to work the same as positive value (go further into the negative to lower accuracy).

- **MaximumRange_RicochetFactor**  `Float`  
The ricochet factor when the gun is in the `MaximumRange_Range`.  
The lower the value is, the lower the chance of a ricochet is. The ricochet chance is still material dependent (higher on iron than on sail).  
For reference, the gattling gun has a ricochet factor of `0.000000` (doesn't bounce off from wood very often, iron is a different story however).

- **LongRange_RicochetFactor**  `Float`  
The ricochet factor when the gun is in the `LongRange_Range`.  
The lower the value is, the lower the chance of a ricochet is. The ricochet chance is still material dependent (higher on iron than on sail).  
For reference, the gattling gun has a ricochet factor of `0.000000` (doesn't bounce off from wood very often, iron is a different story however).

- **EffectiveRange_RicochetFactor**  `Float`  
The ricochet factor when the gun is in the `EffectiveRange_Range`.  
The lower the value is, the lower the chance of a ricochet is. The ricochet chance is still material dependent (higher on iron than on sail).  
For reference, the gattling gun has a ricochet factor of `0.000000` (doesn't bounce off from wood very often, iron is a different story however).

- **Victory Point Cost**  `Int`  
The cost of the gun, in victory point. Negative value is allowed, it will give back victory points. But the AI might not pick the gun anymore (it doesn't like negative cost).

- **Gun Name String ID**  `String`  
The name of the gun. It needs to be a defined string in the headers and has a translated text in the strings `.txt` you are using.  
The value is case sensitive and cannot be empty.

- **Mount Type String**  `String`  
The type of mount. Depending on the value, you might be able to replace the gun by an other one of the same type. The value must be one of the following string :  
`'Light  Mount'`, `'Medium Mount'`, `'Heavy  Mount'`, `'Non-Selectable Special Mount'`, `'Non-Selectable Light   Mount'`, `'Non-Selectable Heavy   Mount'`, `'Non-Selectable Dual Light  Mount'`, `'Non-Selectable Dual Medium Mount'`, `'Non-Selectable Dual Heavy  Mount'`, `'Non-Selectable Dual Mega   Mount'`.  
The value is case sensitive.

- **Exclusion Race**  `String`  
A race that doesn't have access to the gun. The value must be one of the following string :  
`'None'` (`''` also works), `'Navy'`, `'Civilian'`, `'Pirate'`, `'Procyon'`.

- **Can Be Fired While Cloaked**  `Bool`  
`True` makes the gun able to fire even when cloaked.

- **Firing Crew Alert**  `String`  
The dialogue used when firing the gun. The value must be one of the following string :  
`'SPOTTER_SOLARSTORM'`, `'SPOTTER_METEORSHOWER'`, `'SPOTTER_NEBULA'`, `'SPOTTER_WHALES'`, `'SPOTTER_DRAGONS'`, `'GUNNER_FIRE_TORPEDO'`, `'GUNNER_FIRE_MORTAR'`, `'GUNNER_FIRE'`, `'INVALID'` (`''` works too).  
The value is case sensitive.

- **SoundMaxDistance**  `Float`  
The distance from which we hear the gun firing.

- **SoundVolume**  `Float`  
The gun fire sound volume.

## IslandCustomInfoFactory

- **Occlusion Polygon Point # 00-09**  `Vector3`  
Define points for a polygon. It's an occlusion polygon, meaning you can't see through the area (like a nebula).  
The idea is very good, and it works. There is just one problem : the points are not placed relatively to the island. They are instead placed using absolute coordinates on the world map. This means the polygon won't be accurate unless your island is placed exactly at the center of the world map (that's probably why no island in the vanilla game uses this feature).

- **Occlusion Polygon Point Count**  `Int`  
The number of point in the list used for the polygon (from 0 to 9).

- **Race**  `String`  
The race of the island. Must be one of the following string :  
`'None'` (`''` also works), `'Navy'`, `'Civilian'`, `'Pirate'`, `'Procyon'`.  
If the value is `'None'` or any string that is not in the list, the race will be `'Civilian'`.

- **HasAmbientSound**  `Bool`  
`True` if the island plays a sound. The sound is automatically looped.

- **AmbientSoundMaxDistance**  `Float`  
The distance from which we hear the ambient sound. It only works when `HasAmbientSound` is `True`.

- **AmbientSoundName**  `String`  
The file name of the ambien sound, located in the dialogue folder (`Sound/Dialogue` by default). It only works when `HasAmbientSound` is `True`.  
The value is not case sensitive, and can be empty for no sound.

- **Core Damage Section Max HitPoints**  `Int`  
The max hit points of the island's core. When the core reaches 0 hit points from positive damage, the island disappears.

- **AnnounceSighting**  `Bool`  
Only works when `Race` is set to `Civilian`. This will trigger the "town sighted" dialogue.

## MineCustomInfoFactory
It has all the properties of `BulletCustomInfoFactory`. Nothing more, nothing less.

## NebulaCustomInfoFactory

- **Minimum Lightning Spawn Distance From Ships**  `Float`  
This value doesn't seem to work.

- **Minimum Lightning Bolt Length**  `Float`  
The minimum length of the lightning bolt.  
Negative values do the same as `0`.

- **Maximum Lightning Spawn Point Z Amplitude**  `Float`  
The maximum Z amplitude allowed between the 2 points of the lightning bolt.  
Negative values work the same as positive, but backward.

- **Meteor Hit Chance Modifier**  `Float`  
The higher the chance is, the more you'll get hit by meteors if the nebula is set up as a meteor storm.  
The highest logical value is probably `100`. A value bigger than this seems to reduce (or even completely cancels) the chance of getting hit.  
Negative values do the same as `0`.

- **Lightning / Wind / Meteor DamagePotential**  
A `DamagePotential` indicates the damages lightning / wind / meteor can do, as well as fire and critical damage chance. A `DamagePotential` has properties for every single material : `Hull Wood`, `Hull ReInforced Wood`, `Hull Iron`, `Sail Cloth`, `Wall Stone` and `Dragon Scale`. Asteroids use the `Wall Stone` material for damages (it's not specified directly, but it makes sense).   
The `DamagePotential` properties are below.

    - **Chance of Critical Damage**  `Float`  
    A probability, between 0 and 1. The game runs fine if the value goes above or below the limit, but it's only logical to no do that.

    - **Chance of Fire**  `Float`  
    A probability, between 0 and 1. The game runs fine if the value goes above or below the limit, but it's only logical to no do that.

    - **Initial Fire Strength**  `Float`  
    The hitpoints removed by the fire after the 1st tick of damage. The damage is doubled every 6 seconds.  
    The damage can be negative, and the fire will heal the part on fire, restoring its hit points. It is not capped by the max hit points of the part on fire. However, it is capped by the `Int` limit of 2147483647. Heal over this amount and the part will be destroyed.

    - **Damage Lower Bound**  `Float`  
    The lowest damage the lightning / wind / meteor can do.  
    The damage can be negative. If negative, the lightning / wind / meteor will heal the part hit, restoring its hit points. It is not capped by the max hit points of the part. However, it is capped by the `Int` limit of 2147483647. Heal over this amount and the part will be destroyed.

    - **Damage Upper Bound**  `Float`  
    The highest damage the lightning / wind / meteor can do.  
    The damage can be negative. If negative, the lightning / wind / meteor will heal the part hit, restoring its hit points. It is not capped by the max hit points of the part. However, it is capped by the `Int` limit of 2147483647. Heal over this amount and the part will be destroyed.

- **NebulaSoundName**  `String`  
The sound used when a nebula is set up as a nebula in the map file. It's located in the dialogue folder (`Sound/Dialogue` by default).  
The value is not case sensitive, and can be empty for no sound.

- **SolarStormSoundName**  `String`  
The sound used when a nebula is set up as a solar storm in the map file. It's located in the dialogue folder (`Sound/Dialogue` by default).  
The value is not case sensitive, and can be empty for no sound.

- **MeteorShowerSoundName**  `String`  
The sound used when a nebula is set up as a meteor shower in the map file. It's located in the dialogue folder (`Sound/Dialogue` by default).  
The sound only plays when you are inside the meteor shower. When you are outside of the meteor storm, the sound `MeteorStorm_Outside` will play (it's hardcoded in the exe).  
The value is not case sensitive, and can be empty for no sound inside the meteor storm.

## NovaMortarCustomInfoFactory
It has all the properties of `BulletCustomInfoFactory`. Nothing more, nothing less.

## ShipCustomInfoFactory

- **ShipBar Icon Texture**  `String`  
The texture used on the GUI (both bottom bar and weapon bar). It's an entry of the hud file (`hud.hdt`) by default.  
The value is case sensitive and cannot be empty.

- **Selected Indicator Percentage Of Radius**  `Float`  
At a certain distance, the game draws a picking sphere around the object, to make it easier to target with the mouse. This value defines the percentage of the sphere radius used to actually target the object.  
Negative values work the same as positive values. `0` is the same as targeting the meshes hitbox.

- **Distance to Start Sphere Picking**  `Float`  
The distance from which the picking sphere is active. When the distance from the object is closer than this value, the sails of the object becomes semi transparent if needed.  
Negative values work, but you can't techically be closer to the object than `0`.

- **Displayable Shipname String ID**  `String`  
The displayed name of the ship. It needs to be a defined string in the headers and has a translated text in the strings `.txt` you are using.  
The value is case sensitive, and cannot be empty.

- **Ship Race String**  `String`  
The race of the ship. It must be one of the following : `Civilian`, `Navy`, `Pirate`, `Procyon`.  
Anything else will make the ship unselectable in open fleet maps.

- **Is Tender**  `Bool`  
`True` makes the dock points active on the ship.

- **Number of lifeboats**  `Int`  
The number of lifeboats created when the ship is destroyed. Only works if the `Set Lifeboat Creation State` rule action is used in the map file.  
Negative values do the same as `0`.

- **Is Lifeboat**  `Bool`  
`True` makes the ship acts as a lifeboat. The ship can be picked up by other ships, is friendly to everyone and can't be targeted as an enemy. The ship also can't be in a team in an open fleet map. If you try, the ship will spawn at the center of the map and won't be playable.

- **Is Cloakable**  `Bool`  
`True` unlocks the cloack button.

- **Ship Size**  `Int`  
What this value does is still a mystery.

- **Core Damage Section Max HitPoints**  `Int`  
The hit points of the ship, when hitting a part with 0 hp left. The ship gets destroyed when it reaches 0 hit points with positive damages.  
Negative value makes the ship impossible to destroy (unless you do negative damage to bring it back above 0, then do positive damages again).

- **Explosion Effect Name**  `String`  
The name of the effect that plays immediatly after the ship is destroyed.  
The value is case sensitive and cannot be empty.

- **EngineType**  `String`  
A value between `Solar Sail` or `Dark Matter`. In reality, any value different than `Dark Matter` will trigger the energy loss in a nebula.  
The value is case sensitive (it needs to be exactly equal to `Dark Matter` to work).

- **EngineSoundName Emergency**  `String`  
The file name of the sound effect used when going at emergency speed (located in `Sound/SoundEffects` by default).  
The value is not case sensitive and can be empty for no sound.

- **EngineSoundName Full**  `String`  
The file name of the sound effect used when going at full speed (located in `Sound/SoundEffects` by default).  
The value is not case sensitive and can be empty for no sound.

- **EngineSoundName Half**  `String`  
The file name of the sound effect used when going at slow speed (located in `Sound/SoundEffects` by default).  
The value is not case sensitive and can be empty for no sound.

- **Victory Point Cost**  `Int`  
The cost of the ship. Negative cost gives victory point. The AI doesn't seem to pick ships with a negative cost, they could even spawn with 0 ships if they don't have any other choice.

- **Available in Multiplayer?**  `Bool`  
`True` makes the ship available in the ship selection screen.

- **Available Unique Ship Name ID 00-11**  `String`  
There is a total of 11 available names for each ship. Each value needs to be a defined string in the headers and has a translated text in the strings `.txt` you are using.  
Each value is case sensitive and cannot be empty.

- **Max number of "SkillName"**  `Int`  
Each skill can have 0 to X amount of crew member.  
However, the ship needs at least 1 Captain, 1 First Mate, and 1 Gunner per gun (point defense guns don't count) in order to not crash the game.

- **Repair Effect Name**  `String`  
The name of the effect that plays when repairing the ship at an island.  
The value is case sensitive and cannot be empty.

## ShipDebrisCustomInfoFactory

- **LifeTimeMin**  `Float`  
The minimum life time of the floating debris.  
A value higher than `LifeTimeMax` will work, and it seems like the two values are inverted.  
Negative values do the same as `0`.

- **LifeTimeMax**  `Float`  
The minimum life time of the floating debris.  
A value lower than `LifeTimeMin` will work, and it seems like the two values are inverted.  
Negative values do the same as `0`.

## SpaceAnimalCustomInfoFactory

- **Selected Indicator Percentage Of Radius**  `Float`  
At a certain distance, the game draws a picking sphere around the object, to make it easier to target with the mouse. This value defines the percentage of the sphere radius used to actually target the object.  
Negative values work the same as positive values. `0` is the same as targeting the meshes hitbox.

- **Distance to Start Sphere Picking**  `Float`  
The distance from which the picking sphere is active. When the distance from the object is closer than this value, the sails of the object becomes semi transparent if needed.  
Negative values work, but you can't techically be closer to the object than `0`.

- **ShortestTimeBetweenSounds**  `Float`  
The shortest time, in second, between sounds. Negative value acts like 0.

- **LongestTimeBetweenSounds**  `Float`  
The shortest time, in second, between sounds. Negative value acts like 0.

- **Sound_0-9**  `String`  
There are 9 sounds that can be played. Each value is the filename of a sound located in the SoundEffects folder (`Sound/SoundEffects` by default). The sound selection is random.  
Each value is not case sensitive. Leave a value empty for no sound.

- **Report spotting**  `Bool`  
`True` makes the spotter report the space animal.  
Only works when `Report type` is set to `SPOTTER_WHALES`.

- **Report type**  `String`  
Defines which speech the spotter will use when reporting the space animal.  
The only working value is `SPOTTER_WHALES`.

- **Sound Distance**  `Float`  
The distance from which you can hear the sound.  
Negative values are allowed, but act the same as `0`.

## StarMortarCustomInfoFactory
It has all the properties of `BulletCustomInfoFactory`, and 3 additional properties.

- **Magnitude**  `Float`  
The higher the value is, the harder the star mortar repels the objects out. An object with a mass higher than the magnitude won't be repeled.  
Negative values work : a ship will be pulled from the star mortar if the magnitude is negative.

- **MaxRadius**  `Float`  
The radius of the effect area. Negative value doesn't do anything, it acts like 0.

- **Duration**  `Float`  
The name is misleading : the value sets the time the star mortar effect takes to reach the max radius. It doesn't work the same way as grav charge.  
Negative values act the same as 0.

## TorpedoCustomInfoFactory
It has all the properties of `BulletCustomInfoFactory`. Nothing more, nothing less.