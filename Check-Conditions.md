## What this does 

Process end of round condition checks. Automatically handle removal of Surprised condition, tests to remove Poisoned and Broken conditions, and Ablaze damage (including to vehicles).

### Macro

- Makes Endurance tests for all tokens with Poisoned conditions, removing conditions if successful. 
- Makes Cool tests for tokens with Broken conditions, removing conditions if successful. The Roll Dialog is shown so the correct difficulty can be set according to the situation. 
- Removes Surprised condition.
- Applies Ablaze damage, including to vehicles.
- Parameters for the `checkConditions()` function at the top of the macro can be adjusted to 
  - run tests at any time (default: end of combat round only).
  - apply to player-assigned characters (default: actors not assigned to players only).
- Condition checks are reported in the chat log.
  - All tests made are reported as GM-only rolls.
  - A chat message summarises any conditions removed (not shown if none are removed). 
  - The standard system message for applying basic damage is shown for Ablaze damage.
- Tests fallback to Toughness or Willpower if the token doesn't have the correct basic skill.

### User Settings

There are no user settings for this macro.

## Conflicts / Known Issues

* Cancelling a Broken test via the roll dialog aborts all subsequent checks. Workaround: set a high difficulty and/or negative modifier where an actor is considered not in a position to make a Broken test.

## Source
- [Script](https://github.com/Jagusti/fvtt-wfrp4e-gmtoolkit/blob/dev/scripts/macros/check-conditions.js).

## History

- Version 9.1.0. Remove support for Stunned condition check which is [now handled](https://redirect.github.com/moo-man/WFRP4e-FoundryVTT/pull/2507) by the WFRP4e system.
- Version 0.9.4-1. Introduce Check Conditions macro.
- Version 9.0.0. Restore dialog bypass for WFRP4e v9.
- Version 9.1.0. Remove check for Stunned condition (handled by system since WFRP4e 9.1.3).   