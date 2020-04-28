## What this does

Yanks every player into the scene that the GM is on. 

## Conflicts / Known Issues

- Does not [activate the scene](../issues/8).

## Source

```
if (!game.user.isGM) {
  ui.notifications.warn("You don't have permission to pull players to scenes!");
}
for ( let u of game.users.players ) {
  game.socket.emit("pullToScene", game.scenes.viewed.id, u.id);
}
```