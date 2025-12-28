<sup>This page was up to date as of version 4.6.40</sup>\
An item's ``param.txthb`` file is a JSON formatted set of properties that HB will try to parse into data. You do not need to have every single property in a file, as any you don't have will be given its default value, which is displayed in each code block below.

The file starts with a left brace: ``{``, property names go in speech marks with a colon afterwards: ``"property": ``, values go after the colon and will have a comma after them: ``10,`` or ``"stringvalue",`` *unless* it is the last one in the file: ``10`` or ``"stringvalue"``, and finally the file ends with a right brace ``}``

---
### _capeMesh
```json
"_capeMesh": "",
```
*String*\
This property is where you define either a vanilla or custom Mesh for the Cape. It must be the name of a Mesh, such as the ones here: [Meshes-and-ScriptableArmorRenders#capes](https://github.com/Catman-232/Homebrewery/wiki/Meshes-and-ScriptableArmorRenders#capes)

A custom Mesh example would be: ``Catman-Homebrewery-Mesh-WingsCape``\
You can use ``#local#`` instead of your mod's name as a convenience, e.g. ``#local#-Mesh-WingsCape``

Valid values:
- ``cape01``
- ``cape02``

---
### _keepTailUp
```json
"_keepTailUp": false,
```
*Boolean (true or false, no speechmarks)*\
When true, this custom property enables an override in a patch to make the tail not get flattened when wearing the Cape.