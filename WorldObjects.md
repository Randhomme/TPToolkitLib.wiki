# World Objects

On this page, you will find informations about the data found inside world object files (.wot). The world object structure is as follow :
- AIENTITYDEFINITION
- RENDERENTITYDEFINITION
- PHYSICSDEFINITION
- COLLISIONDEFINITION
- CUSTOMINFODEFINITION

## Properties
Each definition has properties defined by a name, a type and a value. You can find details about the types below, as well as the expected value.

### Float
`Float` is a number between `-340282346638528860000000000000000000000` and `340282346638528860000000000000000000000`

### String
`String` is a single quoted string. The string can be empty depending on the property.

### Sound String
The value is the filename of the sound effect found in `SoundEffects` folder. The value can be an empty string.

## AIENTITYDEFINITION
This section lists all the factories available for the AIENTITYDEFINITION, and their properties (name, type, value).

### DragonAI

#### Default SightRange
Float number

### GunAI

### IslandAI
#### Default SightRange
Float number

### MineAI
#### Default SightRange
Float number

### ShipAI

### SpaceAnimalAI

### SpaceObjectAI

### VolcanoAI