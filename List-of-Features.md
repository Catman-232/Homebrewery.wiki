<sup>This page was up to date as of version 4.7.30 (WIP)</sup>\
Homebrewery has many, *many* features since it was first created and released on Thunderstore all the way back in 2025 February 16th. To be honest I can't keep track of most of these in my head, but I'm hoping by writing them down here will hopefully help!

- In the top right of the main menu is `& Homebrewery [VERSION]`, which AppearancePlus used to have and acted as an indicator of mods working.
#
## Patches
Small tweaks to add quality or life improvements, or improve some things.
- The Vanity Mirror is now free.
- Dyes are unperishable (infinite use).
  - [**EasyVanity**](https://thunderstore.io/c/atlyss/p/WatchingPotatoes/EasyVanity/) covers other related features!
- Added a fix to clean "Null" items in the character menus to prevent error spam.
- Custom Dyes stack to 99 unlike Vanilla Dyes.
#
## Characters
Anything related to the characters, like in-game or menus.
- Spread all vanilla Skins, Eyes, Mouths, Tails across the races (except Mouths on Kubolds).
- Custom Parts: Skins, Eyes, Mouths, Hairs. Mouths/Beak Textures for Byrdles. No support for Ears, Tails, Misc (Horns/Antlers/Whiskers/Beaks) *yet*.
- Reenabled the "Mouth" option for Byrdles to allow for swapping Beak Textures.
  - Swapped the default texture to be 02 instead of 01 due to missing nostrils.
- Numbered labels for character parts similarly to [**AtlyssCharacterMenuPlus**](https://thunderstore.io/c/atlyss/p/portalsam/AtlyssCharacterMenuPlus/).
- Scrolling support when hovering over sliders.
- Modify all character slider values per race with different limits for yourself and others. Including proportions and colour values.
- Modify character jiggle physics including the thresolds for activating the jiggles.
- Made the eyes use the "Closed" state when characters blink.
- Hotkeys for changing expression states in the Character Selector/Creator and Vanity Mirror.\
  `F` Open mouth.\
  `E` Closed.\
  `Q` Pissed.\
  `R` Hurt.\
  `W` Up.\
  `S` Down.\
  `A` Left.\
  `D` Right.\
  `Z` Freeze.\
  (Left and Right end up mirrored when the Mirror Body option is toggled on)
- Custom Homebrewery data is saved to `ProfileCollections\Homebrewery`.
#
## Camera Deluxe
All-in-one collection of Camera improvements. You'll need to enable CameraDX via `Homebrewery.CFG` or Chat Commands!
- Change the vanilla camera settings.
- Change the minimum and maximum zoom values.
- Change the camera's rendering distance.
- Make the camera orbit the Headbone instead of the Player Object.
- Make the camera ignore Collision.
- Stop the game from hiding the player model when zoomed in.
- Enable "Extra Keys" for configurable zooming functionality.
- Freecam mode available through chat commands when CameraDX is enabled.
#
## Chat Commands
*Numerous* commands you can use for several features. I suggest you read the [User Manual](https://github.com/Catman-232/Homebrewery/wiki/Chat-Commands) page!
- Condition effects like what Consumables have.
- Change body scale or slider values, and configure your slider limits.
- Control your expression states, and configure the Blink patch.
- Configure the Camera Deluxe settings, and go into freecam mode.
- Toy with and configure the "Food" system.
- Attempt to unstuck yourself.
- Phone call loaded NPCs and skip dialogue options.
- Open redirects to User Manual pages on your browser.
- Print your current XYZ coordinates
- Configure the "Test Dye" values.
- Configure the BepInEx logging of Homebrewery.
- Turn off or on the Fog.
- Use the "Show" feature from the inventory.
- Change the time and weather.
- Configure the Jiggle Physics settings.
- Set your Tail's mode.
- Force reload all Homebrewery files.
#
## Additional Features (Configuration)
More features that can be found and enabled/disabled in `Homebrewery.CFG`. I suggest you read the [User Manual](https://github.com/Catman-232/Homebrewery/wiki/Homebrewery-Configuration) page! (WIP)
- Pressing Slash opens the chatbox with `/` pre-inputted.
- Enabled taking damage and dying in safe zones for some things to function.
- Added a dive jump to the "Unarmed" weapon type using the base Katar dive.
- Disable the loading screen glyphs during phone calls.
- Rescue mechanic when you get stuck in the void.
- Change the rendering distance of nametags.
- Disable Vanity sparkle effects.
- Always use the "Hurt" eyes when at low HP.
- Remove NPC Knockback or Collision.
- Change the volume of weapon and consumable sound effects.
#
##
- Custom items: Helmets, Capes, Chestpieces, Leggings, Weapons, Shields, Dyes, Consumables, Trade Items. No Trinkets yet.
- Weapons get custom stats and Consumables have custom effects.
- Limited custom mesh support through [GLTF](https://thunderstore.io/c/atlyss/p/Marioalexsan/AtlyssGLTF/).
- Homebrewery item shop behind Sally's shop available through Skrit. Featuring pagination and content pack filtering with WASD support for the UI.
- HB Phone (Ctrl+P in-game) with shortcuts to the Storag, World Portal, Vanity Mirror, and Dungeon Portals (not 100% functional currently).
- Hunger/Fullness system for custom consumables, default limit of 5 "Food" but can be configured.