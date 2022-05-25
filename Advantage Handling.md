## What this does 

Adds functionality to automatically handle Advantage updates during combat in key scenarios. 

The functionality supports individual Advantage tracking, as per core rulebook. Group Advantage introduced in Up in Arms is not yet implemented, pending system support for ally and adversary groups. 

### Automation

- **Outmanoeuvring**, where an opponent is wounded without engaging in an Opposed Test during combat. (WFRP p164). 
  - In Foundry, tests should be targeted and handled as unopposed. 
  - The advantage updates are made only when using an Apply Damage option by right-clicking the results card in the chat log (if enabled in settings). 
  - Advantage is increased for the winner and cleared for the loser. 
- **Opposed Tests**, regardless of applying damage. 
  - A new module setting is added to automate Advantage handling when winning or losing opposed tests. This is separate to the Outmanoeuvring setting.
  - Advantage is increased for the winner of a test and cleared for the loser. 
  - No damage needs to have been applied, so this iteration covers situations where a character successfully Dodges or otherwise uses a non-damaging skill to successfully oppose. 
  - Changes are applied as soon as the defender rolls. Be aware that updates may therefore be duplicated if the roll is edited or re-rolled by using Fortune or Dark Deal.
- **Suffering a new Condition** during combat (WFRP p167).
  - This is not applied to Foundry status 'conditions' such as Dead, Grappling and Fear.
  - Advantage is cleared when a new condition is added to a character. In the case of stackable conditions (such as Bleeding), the Advantage loss is not re-applied if the character already has an instance of the condition.  

### Assisted Handling

- **Losing momentum**  to easily reduce combatant Advantage when it has not been accrued in a round (WFRP p164).
  - A new module setting is added to enable or disable dialog prompt at the end of each combat round that allows GMs to see who has last momentum and to select which combatants should lose Advantage.
  - Characters who have not increased Advantage since the start of the round are pre-selected to lose 1 Advantage. 
  - GMs can override default selections before confirming Advantage losses. 
  - Changes made are confirmed in a chat whisper to the GM, which can be revealed to players. 

### Macros

See [Advantage Suite](Advantage-Suite.md) for details of macros. 

### User Settings

![Advantage Handling Settings](uploads/advantage-handling_settings_093.png)
&nbsp;
![Advantage Handling Options](uploads/advantage-handling_093.png)

## Conflicts / Known Issues

None.

## Source
NA

## History

- Version 0.9.3. Extend automation to cover outmanouevring and losing momentum. Restrict Advantage changes to actors in active combat. 
- Version 0.8.0. Introduce damage and opposed test automation.