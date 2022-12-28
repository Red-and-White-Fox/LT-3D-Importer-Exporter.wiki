Little 3D Exporter is a LittleTiles premade structure. It can be found in the LittleTiles creative tab or crafted using the recipe below.

## Crafting

![Crafting](https://i.imgur.com/UIFpOAd.png)

## GUI

Right-clicking on this structure will open a GUI with several options.

![GUI](https://i.imgur.com/VQhd2CK.png)

The GUI boxes are not colored in-game. All boxes have a tooltip in-game when hovering over them. All options are saved after closing the GUI including the input slot.

- ![Red](https://via.placeholder.com/50x15/ff0000/000000.png?text=+) Red text box represents the folder in which the model with all textures will be saved. It can be an absolute path with drive letter at the beginning or a relative path starting in the `.minecraft` directory - if the field stays empty, you can find your exported model in the base folder of your Minecraft instance. The path can contain quotes from Windows' Copy as Path context menu option. Examples: `C:\ExportedModels` or `models` (this will create a folder named `models` in `.minecraft` folder)

- ![Green](https://via.placeholder.com/50x15/00ff00/000000.png?text=+) Green text box represents the output name of your model without extension. Input `My Model` will result in two files named `My Model.obj` and `My Model.mtl`. Leaving this empty will create files with no name, just the extension.

- ![Yellow](https://via.placeholder.com/50x15/ffff00/000000.png?text=+) Yellow slot is the input for exporter. A blueprint is needed in this slot to successfully export it.

- ![Blue](https://via.placeholder.com/50x15/0000ff/000000.png?text=+) Blue button will begin the exporting process. It should not take a long time. After the exporting process is finished, a text message will appear in the chat. Exporting **does** take into account all active resource packs and will properly take textures from them just like you see your blueprint placed in the game. **NOTE that this will rewrite all files with same names in the output folder without warning!**

## Dedicated servers

This mod works on dedicated servers as well. Both client and server have to have this mod installed to work. All destination paths for folders and files are local to the **client**.

## Output format

The exported files are in `.obj` format with `.mtl` used for textures. All textures are located in the `textures` folder next to these files. Textures are separated one by one for each different block/face. Every single color of a block has its own texture. This is due to the fact that LittleTiles and Minecraft in general uses different color blending mode (multiply) than Blender and .obj with .mtl format in general do (additive). Additional options for output format are planned. The texture paths in the .mtl file are relative. That means you always need the `textures` folder right next to the .mtl and .obj file for them to work properly. If you are using Blender as your main software for importing the exported obj models check out the [Working with Blender](Working-with-Blender)