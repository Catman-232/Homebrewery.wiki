[Shortcut back to Consumables "extra"](./How-do-I-make-Consumable-items%3F#extra)
### "hurt"
Does a tiny self-damage effect with the large blood splatter from the Gash ability.

### "cold"
applies the Cold debuff, which has a sort of frozen aura circle emanating from you on the ground for a bit.

### "spicy"
Applies the Burn debuff, which sets you on fire and does minor self-damage over time. This one has a tendency to leave you glowing red, it'll clear if you dash!

### "smoke"
makes the particle effect when consuming the item be a puff of smoke, the same as in Mist Veil.

### "death"
mimics the instant million damage from Execute. It does kill you, and can kill you in Sanctum if you are the host (or in singleplayer).

### "lowgrav"
a dozen or so seconds of reduced gravity when in the air.

### "float"
Kinda like the above but with negative gravity, so you will fly upwards for a couple seconds. Doesn't pull you off of the ground, you have to jump.

### "hyper"
Several seconds of a very fast movement speed buff.

### "invisible"
Pretty much the invisibility from Mist Veil for a couple seconds.

### "bustamove"
Makes you dance for a few seconds, the animation gets interrupted on any action like moving and won't resume.

### "sitdown"
Same as bustamove but for the sit animation, lasts 30s, animation gets cancelled by moving. Condition effect gets cancelled by attacking, casting etc. Just not by moving itself.

### "stopmoving"
Sets your movement speed to 0 for a couple seconds, preventing you from moving.

### "immobilised"
Same as stopmoving, but lasts 30s.

### "drunk"
Applies a special stacking debuff that progressively gets worse with shaking and swaying the camera, changing your movement speed, pulsing the FOV, and increasing the chance that your attacks will miss. It's pretty awful imo haha.

### "superjump"
For a brief moment your jump power is boosted a fair bit.

### "rainbowhair"
Applies a permanent* sliding Hue wheel effect to your hair.

### "rainbowfur"
Applies a permanent* sliding Hue wheel effect to your body and hair.

### "hairwash"
Searches for hair/fur dye effects like the two above and ends them immediately.

### "chestbinded"
Toggles the boobs on/off.

### "megamilk" , "megamilkfast"
Applies a boob growth effect that lasts ten seconds or one second, with about the same total amount of effect.

### "minimilk", "minimilkfast"
As above but for shrinking.

### "cakedup" , "cakedupfast"
Applies a butt growth effect that lasts ten seconds or one second, with about the same total amount of effect.

### "pancakes", "pancakesfast"
As above but for shrinking.

### "muffintop" , "muffintopfast"
Applies a belly growth effect that lasts ten seconds or one second, with about the same total amount of effect.

### "tonedtummy", "tonedtummyfast"
As above but for shrinking.

### "elongate" , "elongatefast"
Applies a Y axis growth effect (Stretches only taller) that lasts ten seconds or one second, with about the same total amount of effect.

### "compact", "compactfast"
As above but for shrinking.

### "wideload" , "wideloadfast"
Applies a X and Z axis growth effect (Width and Depth increases) that lasts ten seconds or one second, with about the same total amount of effect.

### "twiggy", "twiggyfast"
As above but for shrinking.

## Notes
*The effects above that change your character proportions are generally possible to reset just by using the Vanity Mirror (which you can get to quickly via the HB Phone on Ctrl+P), since they don't actually edit the character's saved appearance but the mirror UI notices the values are different even if they are beyond your slider caps.*

*This doesn't work for the height and width ones though since the game doesn't really look at any values beyond the slider itself and it rescales the player object rather than editing a shapekey, so to reset those you just have to edit something minor about your character to get the mirror to let you apply and restore your scale. I will work on making an item that can do this automatically.*

# Effects that can also be applied to Trade Items
[Shortcut back to Trade Items "extra"](./How-do-I-make-Trade-Item-items%3F#extra)
### "fragile"
The item will poof into dust when you try to drop it, other players can see this effect happen.

### "hourlong"
Makes dropped items take an hour to despawn.