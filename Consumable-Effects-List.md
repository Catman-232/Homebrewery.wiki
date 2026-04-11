<sup>This page was up to date as of version 4.7.22</sup>\
[Shortcut back to Consumables "cond1name"](./Properties-that-only-Consumables-have#cond1name)
### "removeall" or "clearall" or "clear"
Ends and removes all other effects immediately, same as if you die.

### "damage"
Does a self-damage effect with the damage number particle. With a Duration setting, this will apply the Power amount per Interval. Setting it to 0 or negative will just make it "Miss", it can occasionally get blocked as well.

### "gash" or "hurt"
Applies the Gash condition effect to you. Does not use Duration, Power or Interval.
> [!IMPORTANT]
> This effect was a vanilla ScriptableCondition that was being applied using a vanilla method that was removed in 12026.a1, so currently it does nothing, I do not yet know if I will be able to reimplement it.

### "cold"
Applies the Cold condition effect to you. Does not use Duration, Power or Interval.
> [!IMPORTANT]
> This effect was a vanilla ScriptableCondition that was being applied using a vanilla method that was removed in 12026.a1, so currently it does nothing, I do not yet know if I will be able to reimplement it.

### "burn" or "spicy"
Applies the Burn condition effect to you. Does not use Duration, Power or Interval.
> [!IMPORTANT]
> This effect was a vanilla ScriptableCondition that was being applied using a vanilla method that was removed in 12026.a1, so currently it does nothing, I do not yet know if I will be able to reimplement it.

### "gravity"
Alters your gravity, positive or negative values accepted. Interval works on this effect but no clue what its actually doing. This effect is Safe Zone Only. I recommend low values like 0.15 for lowered gravity.

### "speed" or "hyper"
Alters your movement speed. Low values only give a small boost while negative boosts reduce your speed. Interval works on this effect but no clue what its actually doing. This effect is Safe Zone Only. I recommend not going too high with the value as this scales as a multiplier, something high can cause you to crash from going too fast. Don't make me have to implement a limit!\
The game directly adds this float to your "Mov Spd%" stat in-game on top of your current Movement Speed: \
```0.01 = 1%, 0.1 = 10%, 1 = 100%, 10 = 1000%```, etc, same applies to negative.

### "jump" or "superjump"
Alters your jump strength. Low values only give a small boost while negative boosts reduce your jump strength.
Interval works on this effect but no clue what its actually doing. This effect is Safe Zone Only. Similar to "speed" above in both problematic and scaling. (I think)

### "hide" or "invis" or "invisible"
Sets you to the invisible state like Mist Veil does. Does not use Power or Interval. This effect is Safe Zone Only.

### "sit" or "sitdown"
Effectively just a macro for sending "/sit" in chat. Does not use Duration, Power or Interval.

### "sit2"
Effectively just a macro for sending "/sit2" in chat. Does not use Duration, Power or Interval. (Normally this would just become /sit for non-Imp & non-Chang, but if a mod alters that, who knows?)

### "dance" or "bustamove"
Effectively just a macro for sending "/dance" in chat. Does not use Duration, Power or Interval.

### "point"
Effectively just a macro for sending "/point" in chat. Does not use Duration, Power or Interval.

### "ponder"
Effectively just a macro for sending "/ponder" in chat. Does not use Duration, Power or Interval.

### "think"
Effectively just a macro for sending "/think" in chat. Does not use Duration, Power or Interval.

### "taunt"
Effectively just a macro for sending "/taunt" in chat. Does not use Duration, Power or Interval.

### "nod"
Effectively just a macro for sending "/nod" in chat. Does not use Duration, Power or Interval.

### "shrug"
Effectively just a macro for sending "/shrug" in chat. Does not use Duration, Power or Interval.

### "clap"
Effectively just a macro for sending "/clap" in chat. Does not use Duration, Power or Interval.

### "drunk"
Applies a special stacking debuff that progressively gets worse with shaking and swaying the camera, changing your movement speed, pulsing the FOV, and increasing the chance that your attacks will miss. It's pretty awful imo haha. Each instance of the effect adds its own Power to the Drunk stat in the CondEffectManager, the same amount is removed when the instance wears off. Does not use Interval.

### "sober"
Removes all drunk effects. Does not use Duration, Power or Interval.

### "rainbowhair"
Applies a permanent* sliding Hue wheel effect to your hair. Does not use Duration, Power or Interval.

### "rainbowfur"
Applies a permanent* sliding Hue wheel effect to your body and hair. Does not use Duration, Power or Interval.

### "rainbowmisc"
Applies a permanent* sliding Hue wheel effect to your misc thing. Does not use Duration, Power or Interval.

### "hairwash"
Searches for rainbow dye effects like the three above and ends them immediately. Does not use Duration, Power or Interval.

### "chestbinded"
Toggles the boobs on/off. Does not use Duration, Power or Interval.

### "boobson"
Toggles the boobs on. Does not use Duration, Power or Interval.

### "boobsoff"
Toggles the boobs off. Does not use Duration, Power or Interval.

### "flattened"
Applies the flattened state to your character. Does not use Power or Interval.\
**Currently disabled due to Kiseff removing the code it was operating with!**

### "knockback"
Hits your character in a random generally upwards direction, does not deal damage. Power scales the force of the hit, but it caps at something like 80 I think. It has a tendency to get you stuck in the ground, if this happens, jumping a couple times will hopefully activate the nudge to save you, hopefully. Does not use Duration or Interval.

### "fallforwards"
Rotates your character to face straight down. Does not use Duration, Power or Interval.

### "fallbackwards"
Rotates your character to face straight up. Does not use Duration, Power or Interval.

### "flip"
Rotates your character to frontflip or backflip, will stop when hitting the ground unless the power is very high, where it gets violent. Power is how much you move per Interval, negative will reverse the direction. Strafe will try to counteract its effects but it just struggles at higher strengths. It has a tendency to get you stuck in the ground, if this happens, jumping a couple times will hopefully activate the nudge to save you, hopefully.

### "spin"
Rotates your character to spin around. Power is how much you move per Interval, negative will reverse the direction.

### "roll"
Rotates your character to roll, like a barrel, it will clip through the ground like flip. Power is how much you move per Interval, negative will reverse the direction. Strafe will try to counteract its effects but it just struggles at higher strengths. It has a tendency to get you stuck in the ground, if this happens, jumping a couple times will hopefully activate the nudge to save you, hopefully.

### "boobs" or "megamilk"
Alters your boobs size. Obviously you won't see anything happen if the boobs *are not* toggled on. 0 duration will apply the Power in one tick only. Interval will add a delay between each application of Power. This effect cannot push your proportions beyond the values defined for the race you are playing as in either ``BepInEx/config/HBLimitCFGs/`` ``HB_*race*_YourLimits.cfg`` or ``HB_*race*_OthersLimits.cfg``

### "butt" or "cakedup"
Alters your butt size. 0 duration will apply the Power in one tick only. Interval will add a delay between each application of Power. This effect cannot push your proportions beyond the values defined for the race you are playing as in either ``BepInEx/config/HBLimitCFGs/`` ``HB_*race*_YourLimits.cfg`` or ``HB_*race*_OthersLimits.cfg``

### "belly" or "muffintop"
Alters your belly size. 0 duration will apply the Power in one tick only. Interval will add a delay between each application of Power. This effect cannot push your proportions beyond the values defined for the race you are playing as in either ``BepInEx/config/HBLimitCFGs/`` ``HB_*race*_YourLimits.cfg`` or ``HB_*race*_OthersLimits.cfg``

### "size" or "heightwidthdepth"
Alters all three axes simultaneously, this applies to axes of your character's Transform, so you will scale proportionately. 0 duration will apply the Power in one tick only. Interval will add a delay between each application of Power. This effect cannot push your proportions beyond the values defined for the race you are playing as in either ``BepInEx/config/HBLimitCFGs/`` ``HB_*race*_YourLimits.cfg`` or ``HB_*race*_OthersLimits.cfg``

### "height" or "elongate"
Alters your height, this applies to the Y axis of your character's Transform (You only stretch taller). 0 duration will apply the Power in one tick only. Interval will add a delay between each application of Power. This effect cannot push your proportions beyond the values defined for the race you are playing as in either ``BepInEx/config/HBLimitCFGs/`` ``HB_*race*_YourLimits.cfg`` or ``HB_*race*_OthersLimits.cfg``

### "heightwidth"
Alters your height and width simultaneously, this applies to the X and Y axes of your character's Transform. 0 duration will apply the Power in one tick only. Interval will add a delay between each application of Power. This effect cannot push your proportions beyond the values defined for the race you are playing as in either ``BepInEx/config/HBLimitCFGs/`` ``HB_*race*_YourLimits.cfg`` or ``HB_*race*_OthersLimits.cfg``

### "heightdepth"
Alters your height and depth simultaneously, this applies to the Y and Z axes of your character's Transform. 0 duration will apply the Power in one tick only. Interval will add a delay between each application of Power. This effect cannot push your proportions beyond the values defined for the race you are playing as in either ``BepInEx/config/HBLimitCFGs/`` ``HB_*race*_YourLimits.cfg`` or ``HB_*race*_OthersLimits.cfg``

### "width" or "wideload"
Alters your width, this applies to the X axis of your character's Transform (You only stretch wider and deeper(?)). 0 duration will apply the Power in one tick only. Interval will add a delay between each application of Power. This effect cannot push your proportions beyond the values defined for the race you are playing as in either ``BepInEx/config/HBLimitCFGs/`` ``HB_*race*_YourLimits.cfg`` or ``HB_*race*_OthersLimits.cfg``

### "girth" or "widthdepth"
Alters your width and depth simultaneously, this applies to the X and Z axes of your character's Transform, so you will scale proportionately. 0 duration will apply the Power in one tick only. Interval will add a delay between each application of Power. This effect cannot push your proportions beyond the values defined for the race you are playing as in either ``BepInEx/config/HBLimitCFGs/`` ``HB_*race*_YourLimits.cfg`` or ``HB_*race*_OthersLimits.cfg``

### "depth"
Alters your depth, this applies to the Z axis of your character's Transform (You only stretch deeper(?)). 0 duration will apply the Power in one tick only. Interval will add a delay between each application of Power. This effect cannot push your proportions beyond the **_Width_** values defined for the race you are playing as in either ``BepInEx/config/HBLimitCFGs/`` ``HB_*race*_YourLimits.cfg`` or ``HB_*race*_OthersLimits.cfg``

### "arms"
Alters your arms size. 0 duration will apply the Power in one tick only. Interval will add a delay between each application of Power. This effect cannot push your proportions beyond the values defined for the race you are playing as in either ``BepInEx/config/HBLimitCFGs/`` ``HB_*race*_YourLimits.cfg`` or ``HB_*race*_OthersLimits.cfg``

### "torso"
Alters your torso size. Obviously you won't see anything happen if the boobs *are* toggled on. 0 duration will apply the Power in one tick only. Interval will add a delay between each application of Power. This effect cannot push your proportions beyond the values defined for the race you are playing as in either ``BepInEx/config/HBLimitCFGs/`` ``HB_*race*_YourLimits.cfg`` or ``HB_*race*_OthersLimits.cfg``

### "voicepitch"
Alters your voice pitch. 0 duration will apply the Power in one tick only. Interval will add a delay between each application of Power. This effect cannot push your proportions beyond the values defined for the race you are playing as in either ``BepInEx/config/HBLimitCFGs/`` ``HB_*race*_YourLimits.cfg`` or ``HB_*race*_OthersLimits.cfg``

### EYESCENTER
Alters your eye state. 0 duration will make it permanent. Does not use Power or Interval.

### EYESCLOSED
Alters your eye state. 0 duration will make it permanent. Does not use Power or Interval.

### EYESUP
Alters your eye state. 0 duration will make it permanent. Does not use Power or Interval.

### EYESDOWN
Alters your eye state. 0 duration will make it permanent. Does not use Power or Interval.

### EYESLEFT
Alters your eye state. 0 duration will make it permanent. Does not use Power or Interval.

### EYESRIGHT
Alters your eye state. 0 duration will make it permanent. Does not use Power or Interval.

### EYESPISSED
Alters your eye state. 0 duration will make it permanent. Does not use Power or Interval.

### EYESHURT
Alters your eye state. 0 duration will make it permanent. Does not use Power or Interval.

### MOUTHOPEN
Alters your mouth state. 0 duration will make it permanent. Does not use Power or Interval.

### MOUTHCLOSED
Alters your mouth state. 0 duration will make it permanent. Does not use Power or Interval.