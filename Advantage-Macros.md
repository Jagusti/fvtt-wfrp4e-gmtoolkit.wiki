## What this does

Adds three separate macros to adjust Advantage for a single selected character token. 
1. Increase Advantage: adds 1 advantage to the character.
1. Reduce Advantage: removes 1 advantage to the character.
1. Clear Advantage: resets the character's advantage to zero.

Notes:
- Only a single selected token is adjusted. 
- If more than one token is selected, the change is applied to the first selected token. 
- Applies to player characters, non-player characters and creatures.

## Conflicts / Known Issues
- It is possible to reduce advantage to below zero. 

## Source

### Add Advantage

```
/* Increases Advantage for the selected token by 0 */

actor.update({"data.status.advantage.value" : Number(actor.data.data.status.advantage.value)+1})
ui.notifications.notify(`Advantage increased by 1 to ${actor.data.name}`)
```

### Reduce Advantage

```
/* Reduces Advantage for the selected token by 1 */

actor.update({"data.status.advantage.value" : Number(actor.data.data.status.advantage.value)-1})
ui.notifications.notify(`Advantage reduced by 1 for ${actor.data.name}`)

```

### Clear Advantage

```
/* Resets Advantage for the selected token to 0 */

actor.update({"data.status.advantage.value" : 0})
ui.notifications.notify(`Advantage reset to 0 for ${actor.data.name}`)
```