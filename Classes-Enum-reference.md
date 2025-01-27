A quick reference of the library's classes and enumerations that are expected to be used/referenced
***

## Enumerations/Variables
Called with `StatusEffectLibrary.` followed by the name you see listed.

### Version
Version of the library being used. Newer versions will override older versions.

### BOSS_STATUS_EFFECT_COOLDOWN
Equal to 240. This is the default duration all bosses use when having a status effect applied to them.

### NUM_STATUS_EFFECTS
Total number of status effects registered to the library

### BlacklistParentChildDistribution
Map of `EntityType` to boolean `true`. Status effects apply along the parent-child chain by default, but these enemies are blacklisted. Contains Clutch by default as it creates an infinite loop that I couldn't figure out how to prevent.

### StatusFlag
An enumeration table that's empty at first, but creates enums on the go as you register your status effects.
The string key names will be equal to a custom-assigned bitflag unique to your status effect.

### BitflagToStatusFlag
An inverse of StatusFlag, the number of the BitFlag as the key mapped to the name of the effect as a string.

### StatusColor
Full of pre-defined colors used by existing status effects in the game. Unused by the library, but present for convenience.
* `FROZEN`
* `PETRIFIED`
* `CONFUSION`
* `SLOW`
* `MIDAS`
* `FRIENDLY`
* `CHARM`
* `FEAR`

## Class
Don't exist in the literal sense, but help group together defined variables for easy reference

### StatusEffects
Holds information about all active status effects
- Flags: `StatusFlag`
- NumStatusesActive: `integer`
- NumIconsActive: `integer`
- StatusEffectData: `{[string]: StatusEffectData}`

### StatusEffectData
Holds information about a single status effect
- Countdown: `integer`
- Source: `EntityRef`
- Icon: `Sprite?`
- DynamicIconPostiion: `boolean?`
- Color: `Color?`
- CustomData: `table`

### StatusConfig
- Icon: `Sprite?`
- DynamicIconPostiion: `boolean?`
- Color: `Color?`
- IgnoreFlags: `EntityFlag?`
- CustomTargetCheck: `boolean?`