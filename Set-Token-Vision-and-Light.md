## What this does

Opens a dialog for quickly changing vision and lighting parameters of the selected token(s). 
- `Night Vision` applies range enhancements to light sources, increasing visibility by 20 yards per rank. 
- The `Blinded` condition and `Dark Vision` trait are supported. 
- Light sources include candles, Davrich lamps, torches and Storm Lantern (shuttered, narrowbeam and widebeam). 
- Additional light emission sources include Petty Magic, Witchlight, Glowing Skin and Ablaze condition. 

Notes:
- Light ranges provided in the rulebook are interpreted as dim at full range, and bright to half range.
- Ranges are provided in yards rather than grid spaces, and assume that the grid distance is also set to yards. 
- `Normal` sight assumes a 2yd vision range. If you prefer zero distance vision, you should use the `No Vision` option.
- Light and vision can be set for multiple selected tokens simultaneously. 

![](uploads/set-token-vision-light_2-0.gif)

### Options

![](uploads/set-token-vision-light_vision-options_2-0.gif)

![](uploads/set-token-vision-light_light-sources_2-0.gif)

## Conflicts / Known Issues

- Requires the [Furnace module](https://foundryvtt.com/packages/furnace/) by KaKaRoTo#4756.
- `No Vision` sets vision to 0, but this will be superceded by any light source / emit value the token has. 


## Notes
- [Source](https://github.com/Jagusti/fvtt-wfrp4e-gmtoolkit/blob/master/scripts/macros/set-token-vision-light.js).