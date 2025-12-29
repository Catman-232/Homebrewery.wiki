<sup>This page was up to date as of version 4.6.40</sup>\
This guide will cover things that are also on [Thunderstore's wiki.](https://wiki.thunderstore.io/)

Thunderstore mods are uploaded as ``zip`` files containing four metadata files, plus whatever the mod's content is, which will be inside the ``plugins`` folder, your ``HomebreweryFiles`` should be inside this folder. It is <ins>**mandatory**</ins> that it is a ``zip`` file, it <ins>**cannot**</ins> be one of those fancy alternatives like ``7z`` or ``rar`` because those require specific programs to be handled, r2Modman uses your operating system's innate ability to handle ``zip`` files in order to install mods. 

The four metadata files are ``manifest.json``, ``icon.png``, ``README.md`` and ``CHANGELOG.md``. The Changelog file is optional but recommended so people can know what has even been changed/added in an update.

---
# manifest.json
This is what the content of this file typically looks like. All of these properties are mandatory to be here except "author" which isn't actually used by Thunderstore, your Thunderstore "team" name may not end up being the same as it, since this property has nothing to do with that at all.
```json
{
  "name": "ExamplePack",
  "author": "Catman",
  "version_number": "1.0.0",
  "website_url": "https://github.com/Catman-232/Homebrewery/wiki/Homebrewery-User-Manual",
  "description": "This is an example of a Homebrewery content pack!",
  "dependencies": [
    "Catman232-Homebrewery-4.6.40"
  ]
}
```
If you want to make sure your file is correct, use [Thunderstore's manifest validator page.](https://thunderstore.io/tools/manifest-v1-validator/) You will need to have made a "team" in order to select it in the drop-down list.

### name
Must remain the same between updates, as this is part of the identifier for the mod. If you change the name and upload the package, it will become a separate mod! You **cannot** have spaces in the name, use underscores instead, Thunderstore will replace them with spaces on the mod's page. You shouldn't put your username or "team" name into the mod name, as it will be redundant - Thunderstore will name the mod package as ``TeamName-ModName-Version``, and the mod manager will install it as ``TeamName-ModName``. That resulting folder name is what HB consider's the mod's name internally.

### author
This is not actually a property that Thunderstore uses, rather this is the equivalent to a TeamName that r2Modman will use when you import a mod locally. Because of that, it's ideal to have it be the same as that TeamName anyway.

### version_number
Must be in that three numbers separated by periods format which represents a count of Major . Minor . Patch updates. It is conventional to set one to 0 if you have increased the one to its left. (E.g. 1.2.13 becomes 1.3.0). When you want to update the mod, you need this version number to be at least 1 Patch higher than the current version. You obviously cannot submit a lower version or the same version. It doesn't matter what version number you start with, 0.0.1 is fine, and is good for representing something that is work in progress.

### website_url
Use this to link to a social media account, or whatever else you want. You must leave this set to ``""`` if you have no website you want to link to, but I recommend linking to [this Github wiki](https://github.com/Catman-232/Homebrewery/wiki/Homebrewery-User-Manual), or the [Atlyss Modding Central Discord server.](https://discord.gg/hQceRJ7pEW)

### description
This is the tagline description that appears in the mods list under the mod's name and icon. Keep it brief, you can use the readme file for in-depth description of the mod's contents.

### dependencies
This is an array of the dependency strings of mods that your mod requires in order to function, which in your case will just be ``Catman232-Homebrewery-4.6.40``. You don't really need to add or remove anything from here unless you feel the need to raise the version number of Homebrewery to the current one, but the mod manager will automatically get the latest version of any dependencies anyway, so you do not need to update this string just because Homebrewery has updated. Reasonably, you could add someone else's content pack's dependency string here if you were using a custom model from their pack, you can easily find the dependency string on the mod's page on Thunderstore.

**You should not have the dependency strings for AtlyssGLTF, CodeYapper, or anything else Homebrewery depends on! The mod manager will pull those through the dependencies that Homebrewery itself has, adding them to your content pack will cause unexpected behaviour to occur when handling the mod installs!**

---
# icon.png
Must be a PNG that is 256 x 256px resolution. Not really much else to say, do your best to show off the mod in the icon or make some eye catching logo for it. You can put images into the readme, so don't worry if you cannot fit much into the icon.

---
# README.md and CHANGELOG.md
This is practically a text file with fancy formatting tags. Sites like Github, Wikipedia and many others often use the same formatting tags or are at least based upon them. Thunderstore uses most of what Github uses. Discord's post formatting is also very familiar. If you want to see what your file would look like on Thunderstore, you can use their [Markdown Preview page.](https://thunderstore.io/tools/markdown-preview/)

If you want to use a formatted URL, it's just like it is in Discord: ``[The text you see](https://website.com)``

If you want to embed an image, it's practically the same thing: ``[Alt text for the image](https://website.com/image.png)`` The text is used when the image doesn't load, I think screen readers also read that out too.

The Changelog file is the same type of file as the Readme, but it is conventional to use it to list additions, changes etc. I recommend using a format like this one: https://keepachangelog.com/en/1.1.0/

---
# HB_Info.json
```json
"Name": ""
```
*String*\
You can include this optional file inside of your HomebreweryFiles folder (not the subfolders!) to override the name of your folder and instead have it match the name in the file, for example, this is what Homebrewery has in its folder.

```json
{
	"Name": "Catman-Homebrewery"
}
```

It is still advised to use the ``TeamName-ModName`` format that Thunderstore will give your mod!

---
Now, on to the next part: [How to upload to Thunderstore](https://github.com/Catman-232/Homebrewery/wiki/How-to-upload-to-Thunderstore)