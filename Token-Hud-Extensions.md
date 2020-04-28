## What this does

- Adds **Run** distance to Token Hud, including tooltips for Move value, plus Walk and Run mode distances.
- Adds **Initiative** to Token Hud, including tooltip for Agility values.
  - Initative and Agility are only displayed in active scenes.
- Adds **Fortune**, **Resolve**, and **Corruption** to Token Hud, including tooltips for Fate, Resilience and Sin values respectively.
  - These are only displayed for player characters.
- Updates **Condition** menu: 
  - repositions to avoid overlapping with the Initiative hud extension.
  - alters the styling to make condition icons more visible.
- Right click a token to bring up the extended token hud info. 

### NPCs and Creatures (Inactive Scenes)
![](uploads/token-hud-ext_npc-inactive_0-2.png)

### Player Characters 
#### Corruption and Sin
![](uploads/token-hud-ext_pc-corruption-inactive_0-2.png)

#### Fortune and Fate
![](uploads/token-hud-ext_pc-fate-inactive_0-2.png)

#### Resolve and Resilience
![](uploads/token-hud-ext_pc-resolve-inactive_0-2.png)

### Initiative and Agility (Active Scenes)
![](uploads/token-hud-ext_pc-initiative-active_0-2.png)

## Conflicts
- Visual conflict with the tooltip feature of **Virtual Tabletop Assets - Party Overview**. 
  - [Workaround](conflicts#virtual-tabletop-assets---party-overview).

## Notes
- [Source](https://github.com/Jagusti/fvtt-wfrp4e-gmtoolkit/blob/master/scripts/token-hud-extension.js)
