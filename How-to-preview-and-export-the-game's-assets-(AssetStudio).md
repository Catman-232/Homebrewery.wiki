<sup>This page was up to date as of version 4.6.40</sup>\
To do this we can use AssetStudioMod, you can get it from the most recently active repo for it here:\
https://github.com/aelurum/AssetStudio/releases/latest

In the Assets section, click on one of the zips named ``AssetStudioModGUI-Net etc``. The ``AssetStudioModGUI_net9_win64.zip`` one will probably be the best one to pick. This zip contains the program itself, not an installer, so put it somewhere you want it to be and extract it.\
![AssetStudio folder in some random folder](../raw/main/User%20Manual%20Images/AssetStudio/01.png)\
![Inside AssetStudio folder](../raw/main/User%20Manual%20Images/AssetStudio/02.png)\
Don't worry if the folder name and the files are not the same as shown here, these pics were from a different fork of AssetStudio that doesn't 100% work with the Unity version that Atlyss is now using.

Double click on ``AssetStudio.GUI.exe`` to open it up. You see two things appear, a cmd window you can leave alone, and the GUI itself.
![AssetStudioGUI and the cmd window](../raw/main/User%20Manual%20Images/AssetStudio/03.png)

Click on ``File`` and ``Load Folder``, then find your game install location, select the ``ATLYSS_Data`` folder and click ``Select Folder`` in the bottom right.\
![File > Load Folder](../raw/main/User%20Manual%20Images/AssetStudio/04.png)\
![Select Folder on ATLYSS_Data](../raw/main/User%20Manual%20Images/AssetStudio/05.png)

You should now see this stuff in the ``Scene Hierarchy`` tab:\
![Scene Hierarchy populated](../raw/main/User%20Manual%20Images/AssetStudio/06.png)

Don't worry about that, instead click on ``Asset List`` to see the big list of game assets!\
![Asset List tab](../raw/main/User%20Manual%20Images/AssetStudio/07.png)\
This might be overwhelming as this is every single object in the resources, no matter if it's even particularly readable, you can preview Texture2D and Mesh objects in here though.

Use the ``Filter Type`` dropdown menu to specify the data type to show in the Asset List. So for example, click Mesh to make the list only show Mesh type objects. Do the same for Texture2D as well.\
![Filter Type dropdown, hovering Mesh](../raw/main/User%20Manual%20Images/AssetStudio/08.png)\
![Asset list filtered](../raw/main/User%20Manual%20Images/AssetStudio/09.png)

A lot of that is still useless junk to you though, so sort by the ``Container`` field (Click on it, twice so it will put blanks to the bottom) to be able to find the files that are actually properly defined as assets. This container string represents the folder tree in Unity Editor, developers use this to keep their assets organised!\
![Container field sorted](../raw/main/User%20Manual%20Images/AssetStudio/10.png)

Generally, all the meaningful assets can be found inside the container ``_graphic/_mesh/0``, so you can use the search bar to filter to the objects that have that as part of their container path. You can hover over the little boxes like "Container" and stretch them to display the paths in full.\
![Using the search field](../raw/main/User%20Manual%20Images/AssetStudio/11.png)\
Kiseff has named the sub-containers accordingly:
- ``00_player`` - Meshes and textures for bodies, body parts (3D and 2D), gear parts and ScriptableArmorRender meshes
- ``01_creep`` - Enemy models and textures
- ``02_friendlynpc`` - NPC models and textures
- ``03_item`` - Meshes and textures for items, including weapons and shields

Click on one of these Mesh objects to see it in the preview window on the right.\
![Previewing a Mesh](../raw/main/User%20Manual%20Images/AssetStudio/12.png)\
You can click and drag to spin it around!

Or if you're looking at Texture2Ds:\
![Previewing a Texture2D](../raw/main/User%20Manual%20Images/AssetStudio/13.png)

To export stuff, first check the export settings in the ``Options`` dropdown menu, in ``Export options``\
![Options > Export Options](../raw/main/User%20Manual%20Images/AssetStudio/14.png)\
![Export Options window](../raw/main/User%20Manual%20Images/AssetStudio/15.png)

I'll be honest with you, I don't really know what some of those Fbx ones mean, I just know that exporting the models makes it into an FBX file and some of those toggle what aspects get exported along with it. What I do recommend though is setting ``Group exported assets by`` to ``container path``, as this will export assets in a folder tree that matches the container string.\
![Container path setting](../raw/main/User%20Manual%20Images/AssetStudio/16.png)

So now, you right click on a file you want to export (Or you can select multiple by holding control and clicking them each, or by holding shift to select everything up to what you click). Click on ``Export Selected Assets``. Choose an output folder to export to and click ``Select Folder``.\
![Right click context menu, Export Selected Assets](../raw/main/User%20Manual%20Images/AssetStudio/17.png)\
![Select Folder window](../raw/main/User%20Manual%20Images/AssetStudio/18.png)

It will automatically open the output folder when it is done.\
![The output folder opened](../raw/main/User%20Manual%20Images/AssetStudio/19.png)\
![The file inside its folder tree](../raw/main/User%20Manual%20Images/AssetStudio/20.png)