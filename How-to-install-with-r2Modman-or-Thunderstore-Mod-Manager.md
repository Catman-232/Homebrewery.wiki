<sup>This page was up to date as of version 4.6.40</sup>\
I suggest [**r2modman**](https://thunderstore.io/c/atlyss/p/ebkr/r2modman/) over Thunderstore's Mod Manager. Besides being better, the other keeps running into issues, especially for Homebrewery. Such as missing folders or being unable to install at all.

1. Go to Homebrewery's Thunderstore page and click the "Install with Mod Manager" button.\
![Install with Mod Manager](../raw/main/User%20Manual%20Images/r2mmMethod/01.png)\
\
You might get a message window popup that looks like this:\
![Open ror2mm link](../raw/main/User%20Manual%20Images/r2mmMethod/02.png)\
This is just your web browser asking if you want it to open and/or call upon the mod manager, click "Open Link" and it will do its work.\
\
You should end up with this, you probably know this already if you've used this mod manager before.\
![r2Modman UI](../raw/main/User%20Manual%20Images/r2mmMethod/03.png)

2. It's installed, yes, but you should probably familiarise yourself with where custom items/parts go if you want to make some stuff locally. In the Settings pane, under the Locations tab, there is the button "Browse profile folder".\
![Browse profile folder in r2Modman Settings](../raw/main/User%20Manual%20Images/r2mmMethod/04.png)\
\
Clicking on that will open Windows Explorer to the folder that represents your BepInEx install and the mods you have.\
![Mod profile folder, highlighting BepInEx folder](../raw/main/User%20Manual%20Images/r2mmMethod/05.png)\
\
Go into BepInEx, into config, ContentPacks and then ``User-CustomStuff``\
![Inside BepInEx folder, highlighting config folder](../raw/main/User%20Manual%20Images/r2mmMethod/06.png)\
![Inside config folder, highlighting ContentPacks folder](../raw/main/User%20Manual%20Images/r2mmMethod/07.png)\
![Inside ContentPacks folder, highlighting User-CustomStuff folder](../raw/main/User%20Manual%20Images/r2mmMethod/08.png)\
This folder mimics a blank content pack without any of the Thunderstore metadata files, if you're after a template for your content pack then I'd instead recommend cloning ``Catman-ExamplePack`` and removing the example items.

If you are using Thunderstore Mod Manager, you may notice some missing folders, this is because TSMM skips copying folders that are empty. You can go to
```
%APPDATA%\Thunderstore Mod Manager\DataFolder\ATLYSS\cache\Catman232-Homebrewery
```
(Or use Run), open the folder with the Homebrewery version you installed, and copy the ContentPacks folder from `\VERSION\config\ContentPacks` and drag it to the one in your local config folder instead, click replace if prompted.