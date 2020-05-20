## Events
Events are the name of the objects which are placed within a level.

### Always events
_Always_ events are a special type of events which need to get called in by either another event or some game function. For example, the Hunter event requires the bullet _always_-event in order to work. These events can be placed anywhere on the map as they're merely there to be stored in memory when loading the map. They're not visible on their own.
In the Mapper the always events have a slightly different structure to normal events due to the link index not being present. On GBA and DSi the link index is always 0xFFFF for always events. In the Rayman 2 prototype the always events are in a separate array with no x and y coordinated.

### Event values
- **Type**: Specifies how the event logic should be handled (this is hard-coded in the game executable).
- **DES** ("dessin", drawing in French): Specifies the sprite group to use for the event. On PC this is an index, while most other platforms use pointers.
- **ETA**: Specifies the state group to use. On PC this is an index, while most other platforms use pointers.
- **Etat** (state in French): The primary event state. Specifies things such as which animation to use, how the event logic should be handled etc.
- **SubEtat**: The sub-state values.
- **Layer**: The layer (1-7) the event appears on. Most of these values are ignored in favor of hard-coded ones.
- **OffsetBX/BY**: The event offset.
- **FollowEnabled**: Specifies if the event has collision (Rayman can stand on it).
- **FollowSprite**: Specifies which sprite has collision.
- **OffsetHY**: Specifies the collision offset from the follow sprite on the y-axis.
- **HitPoints**: Specifies the hitpoints for an enemy or a special event-specific value (such as a flip flag, color flag etc.)
- **HitSprite**: Specifies which sprite damages Rayman.

### Commands
Each event has commands, which act as parameters based on the type. While all values are bytes, some parameters are treated as signed bytes.

## Palettes
Every version of Rayman 1 uses a limited number of palettes, but they're handled slightly differently between each version.

### PC
On PC every level has 3 palettes (1 in Designer) with 255 colors. The palette is split into sections (event colors, tile colors and background colors). In levels where the tiles require more than the available colors it will swap between the 3 palettes based on the palette changer event, which acts as a sort of trigger based on either the X or Y position of the player.

### Sony PlayStation
On PS1 there are multiple 255-color palettes available which the sprites and tiles can utilize from the V-Ram.

### Sega Saturn
Similarly to PS1 there are multiple 255-color palettes to use.

### Atari Jaguar
(...)

### GameBoy Advance
On GBA there are always 16 palettes with 16 colors each for the background and for the foreground. 6 of the background palettes are used for the background while the remaining 10 are for the tiles. All of the foreground palettes are used for the sprites.

### Nintendo DSi
(...)