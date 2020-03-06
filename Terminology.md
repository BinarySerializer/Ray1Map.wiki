## Events
Events are all of the objects in the which are not stationary.

### Always events
_Always_ events are events which function together with another normal event. For example the Hunter event requires the bullet _always_-event in order to work. These events can be placed anywhere on the map as they're merely there to be stored in memory when loading the map. They're not visible on their own.

### Event values
- Type specifies how the event logic should be handled (this is hard-coded in the game executable).
- DES ("dessin", drawing in French) specifies the sprite group to use for the event.
- ETA specifies the ETA group to use to find the sprite animation.
- Etat (state in French) specifies which animation to use, along with how the event logic should be handled.
- SubEtat is a sub-property to Etat.

### Commands
Each event has commands, which act as parameters based on the type. These always end with 33 255. While all values are bytes, some are treated as signed bytes.

## Palettes
Every version of Rayman 1 uses a limited number of palettes, but they're handled slightly differently between each version.

### PC
On PC every level has 3 palettes (1 in Designer) with 255 colors. The palette is split into two parts, one for event colors and one for tile colors. In levels where the tiles require more than the available colors it will swap between the 3 palettes based on the palette changer event, which acts as a sort of trigger based on either the X or Y position of the player.

### Sony PlayStation
On PS1 (except for NTSC-J) each world file contains a list of palettes with 255 colors. Each tile then specifies the palette and color index.

### Sega Saturn
(...)

### GameBoy Advance
On GBA the games uses 16 palettes with 16 colors each.