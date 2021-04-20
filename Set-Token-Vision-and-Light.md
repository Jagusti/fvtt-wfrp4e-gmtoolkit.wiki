## What this does

Opens a dialog for quickly changing vision and lighting parameters of the selected token(s). 
- `Night Vision` applies range enhancements to light sources, increasing visibility by 20 yards per rank. 
- The `Blinded` condition and `Dark Vision` trait are supported. 
- Light sources include candles, Davrich lamps, torches and Storm Lantern (shuttered, narrowbeam and widebeam). 
- Additional light emission sources include Petty Magic, Witchlight, Soulfire, Glowing Skin and Ablaze condition. 

### Notes
- Ranges are provided in yards rather than grid spaces, and assume that the grid distance is also set to yards. 
- Light and vision can be set for multiple selected tokens simultaneously. 

### Options

#### Vision Type

![](uploads/set-token-vision-light_vision-options_0-2.png)

- Vision settings are assumed to be used in dim light or night conditions, where there is typically some ambient lighting. 
- In daylight or bright conditions, global illumination in the scene is usually more relevant. 

| Vision Type  | DimSight Range (yards) | BrightSight Range (yards) | Reference / Notes                                            |
| ------------ | ---------------------- | ------------------------- | ------------------------------------------------------------ |
| Normal       | 5                      | 0                         | Default DimSight distance can be adjusted by GM in module settings. BrightSight is cleared in favour of using BrightLight source range. |
| Blinded      | 0                      | 1                         | BrightSight range is applied assuming the character is exposed to dazzling blindness conditions. True blindness may be better represented with the `No Vision` option. |
| Night Vision | 20 per Rank + DimLight | 20 per Rank               | WFRP4e p141 and p339. Described as clear visibility, so BrightSight is set based on 20 yards per Talent Rank. Further DimSight is based on available light source to reflect effective extension of illumination distance of light sources. <br /> Night Vision requires that Darkness Level in the scene is at less than 100% or the token is emitting light (DimLight > 0) or global illumination is on for the scene (or any combination of these conditions). |
| Dark Vision  | 120                    | 0.5 x DimSight            | WFRP4e p339. Equivalent to daylight. BrightSight is set as half DimLight. <br />Default DimSight distance can be adjusted by GM in module settings. |
| No Vision    | 0                      | 0                         | For use in pitch dark situations without ambient light. Clears token light emission ranges as well as sight. |

#### Light Sources

![](uploads/set-token-vision-light_light-sources_0-6_annotated.png) 

- Light source ranges provided in the rulebook are interpreted as dim at full range.
- Pre-defined token settings for each of the light emission options are as below.  

| Source                     | Light | Animation | Colour | Reference / Notes                                            |
| :------------------------- | ---------------------- | ---------------------- | ---------------------- | ---------------------- |
| Matches | Dim Radius: 5<br />Bright Radius: 2 | type: “torch”, <br />intensity: 3,<br />speed: 8 | colour: #ffaa00<br />intensity: 0.2 | Matches are available as trappings for various careers, but no lighting information is provided in the standard rules. |
| Candle                     | Dim Radius: 10<br />Bright Radius: 5 | type: “torch”, <br />intensity: 8,<br />speed: 8 | colour: #ffaa00<br />intensity: 0.3 | WFRP4e p309.                                                 |
| Davrich Lamp               | Dim Radius: 10<br />Bright Radius: 5                         | type: “torch”, <br />intensity: 4,<br />speed: 4 | colour: #ffaa00<br />intensity: 0.4 | WFRP4e p309. Same range as *Candle*, with bright flare in explosive gases. |
| Torch                      | Dim Radius: 15<br />Bright Radius: 7.5                       | type: “torch”, <br />intensity: 7,<br />speed: 7    | colour: #ffaa00<br />intensity: 0.5  | Not defined.(*) Assumed to be between *Lantern* and *Candle*, based on Petty Magic *Light* spell description. |
| Lantern                | Dim Radius: 20<br />Bright Radius: 10 | type: “torch”, <br />intensity: 1,<br />speed: 2 | colour: #ffcc66<br />intensity: 0.7 | WFRP4e p309.                                                 |
| Storm Lantern (Broadbeam) | Dim Radius: 20<br />Bright Radius: 10 | type: “torch”, <br />intensity: 1,<br />speed: 1 | colour: #ffcc66<br />intensity: 0.5 | WFRP4e p309.                                                 |
| Storm Lantern (Narrowbeam) | Dim Radius: 30<br />Bright Radius: 20<br />Emission Angle: 60 | type: “torch”, <br />intensity: 1,<br />speed: 1 | colour: #ffcc66<br />intensity: 0.7 | WFRP4e p309.                                                 |
| Light (Petty Magic)    | Dim Radius: 15<br />Bright Radius: 7.5 | type: “torch”, <br />intensity: 1,<br />speed: 1 | colour: #99ffff <br />intensity: 0.5 | WFRP4e p241. Same range as *Torch* by default. Intensity can be increased or decreased to *Lantern* or *Candle*. |
| Witchlight             | Dim Radius: 20<br />Bright Radius: 10 | type: “chroma”, <br />intensity: 6,<br />speed: 2 | colour: #99ffff<br />intensity: 0.7 | WFRP4e p234. No range specified. Assumed as equivalent to a *lantern* based on description of a “glow” as bright as a “bonfire”. |
| Glowing Skin               | Dim Radius: 10<br />Bright Radius: 3 | type: “torch”, <br />intensity: 5,<br />speed: 5 | colour: #ffbd80<br />intensity: | WFRP4e p184. Same range as a *Candle*.                       |
| Ablaze                 | Dim Radius: 15<br />Bright Radius: 7.5 | type: “torch”, <br />intensity: 9,<br />speed: 5 | colour: #ff7733<br />intensity: 0.5 | WFRP4e p167. No range specified. Assumed as equivalent to a *Torch*. No allowance made for size of affected character or number of *Ablaze* conditions in effect. |
| Pha’s Protection           | Dim Radius: WP Bonus<br />Bright Radius: WP Bonus | type: “sunburst”, <br />intensity: 4,<br />speed: 4 | colour: #ffddbb<br />intensity: 0.6 | WFRP4e p253. Range based on caster’s Willpower Bonus. |
| Soulfire               | Dim Radius: 15<br />Bright Radius: 7.5 | type: “fog”, <br />intensity: 7,<br />speed: 7 | colour: #ff7733<br />intensity: 0.5 | WFRP4e p235. No range specified. Described as equivalent to *Ablaze* condition, with the caster bathed in unholy flames in the colour of their Lore. |

(*) The [Unofficial FAQ](https://docs.google.com/document/d/1HGKAP-IbHodpm4Cmdn98HUhJwG-J7nZg-iTliDDlZSM/edit#heading=h.iimqe81krmle) suggests 20 yards illumination for a torch, which would pitch it the same as a lantern. 

## Conflicts / Known Issues

- `No Vision` sets vision distance to 0 yards, but any light source / emit value the token has (or that is in line of sight) will still provide illumination that the player will be able to see. 
- The native Foundry `Transition to Darkness` button will  progress the scene's Darkness Level to 100%. This will be too dark for Night Vision to be applied unless the token has a light (characterised by a DimLight value > 0) or global illumination is on. 

## Notes
- [Source](https://github.com/Jagusti/fvtt-wfrp4e-gmtoolkit/blob/master/scripts/macros/set-token-vision-light.js).