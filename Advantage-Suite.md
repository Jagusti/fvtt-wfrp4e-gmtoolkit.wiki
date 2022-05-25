## What this does

### Advantage Macros

Adds three separate macros to adjust Advantage for a single selected character token. 

1. Increase Advantage: adds 1 Advantage to the character.
1. Reduce Advantage: removes 1 Advantage to the character.
1. Clear Advantage: resets the character's Advantage to zero.

Notes:
- Applies to player characters, non-player characters and creatures.
- Advantage can be adjusted on Unlinked tokens without affecting the base actor.
- The token must be selected, not targeted.
- If more than one token is selected, the user is prompted to select a single one only. 

### Automatically Reset Advantage

Adds a module setting that (independently of the macros) can be configured to automatically clear advantage of all tokens in the scene, at:

- both start and end of combat (default module behaviour)
- start of combat encounter only
- end of combat encounter only 
- not at all (uses default system behaviour)

Notes:

- This GM Toolkit setting applies to *all tokens in the encounter scene*, not just those in the combat tracker. 
- The default WFRP4e system behaviour is to automatically clear advantage for *all combatants only* when an encounter is ended. 
- Start of combat is treated as when the `Begin Combat` button is pressed in the Combat Tracker.
- End of combat is treated as when the `End Combat` button is pressed in the Combat Tracker.

![](uploads/advantage-settings_0-5.png)

## Conflicts / Known Issues
- None
- ~~It is possible to reduce advantage to below zero~~. Fixed 0.2.1
- ~~Advantage changes to unlinked tokens apply to base actor.~~ Fixed 0.5.

## Source

- [Advantage User Settings and Reset](https://github.com/Jagusti/fvtt-wfrp4e-gmtoolkit/blob/dev/scripts/advantage.js)
- [Add Advantage](https://github.com/Jagusti/fvtt-wfrp4e-gmtoolkit/blob/master/scripts/macros/add-advantage.js)
- [Clear Advantage](https://github.com/Jagusti/fvtt-wfrp4e-gmtoolkit/blob/master/scripts/macros/clear-advantage.js)
- [Reduce Advantage](https://github.com/Jagusti/fvtt-wfrp4e-gmtoolkit/blob/master/scripts/macros/reduce-advantage.js)

