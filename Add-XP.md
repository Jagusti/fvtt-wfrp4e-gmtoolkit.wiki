## What this does 

### Macro

Adds a fixed amount of XP to _targeted_ tokens. 

- Multiple tokens can be targeted at once, and each will be adjusted by the same XP.
- The tokens must be targeted, not simply selected.
- The XP shift can be altered in [user settings](#user-setttings). Default is 50XP. 
- The change and new amounts are confirmed in the chat log.

![Add XP](uploads/add-xp_0-2-1.gif)

### User Settings

Adds user configuration options to:

- Override the `default amount` of XP to apply.
  - Module default is 50XP. 
- `Prompt` for the XP amount to be added:
  - Checked: 
    - the user is prompted for the amount of XP to apply.
    - the default amount specified above is pre-populated in a dialog box. 
  - Unchecked (default module setting): 
    - simply applies the default amount of XP without adjustment or prompt. 
    - this is the original and default Add XP behaviour.

![](uploads/xp-settings_0-5.png)

Notes:

- Entering a negative or non-whole number in the `Default Amount` setting will force this this to 0 after saving the settings.
- A negative amount of XP can be set in the prompt.
  - This will reduce the targeted characters total XP to a minimum of 0.
  - **Caution:** In this way, *Current XP can fall below 0,* especially if more XP has been Spent than the Total. 
- Experience points are rounded off to the nearest whole number.

## Conflicts

None.

## Source
- [Script](https://github.com/Jagusti/fvtt-wfrp4e-gmtoolkit/blob/master/scripts/macros/add-xp.js).
- The [original version](https://github.com/CatoThe1stElder/WFRP-4th-Edition-FoundryVTT/wiki/Macro-Repository#add-xp) of this macro was developed by DasSauerkraut#3215.