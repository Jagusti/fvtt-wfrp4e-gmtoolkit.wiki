## What this does 

Notifies GMs of any players that do not have a character assigned to them. 
GM Toolkit calls these Foundry VTT users *Spectators*.  
Spectators and unassigned characters may not be correctly identified by other Toolkit functionality, such as the Send Dark Whispers or Add XP macros, which can result in them not behaving as expected.

![Spectator Notice: UI](uploads/spectator_notice_ui_094.png)
- A persistent error notification is shown if the player roster includes Spectators. 
- The notification links back to this wiki page. 
- The notification can be suppressed in module settings. 

![Spectator Notice: Console](uploads/spectator_notice_console_094.png)
- A console message is also logged, regardless of whether the Spectator notice is suppressed. 

Note: GMs and Assistant GMs are never considered to be Spectators, so will not be listed in the Spectator notices.

### User Settings

Notices are shown by default, but can be removed Suppress Spectator Notice (default: unchecked).

![Suppress Spectator Notice Setting](uploads/spectator_notice_settings_094.png)

## Conflicts / Known Issues

* None

## Source
- NA

## History

- Version 0.9.4. Introduce Spectator warning. 
