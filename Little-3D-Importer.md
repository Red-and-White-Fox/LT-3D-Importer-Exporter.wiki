Little 3D Importer is a LittleTiles premade structure. It can be found in the LittleTiles creative tab or crafted using the recipe below.

## Crafting

![Crafting](https://i.imgur.com/WUeV1ov.png)

## GUI

Right-clicking on this structure will open a GUI with several options.

![GUI](https://i.imgur.com/qVbH8eX.png)

The GUI boxes are not colored in-game. All boxes have a tooltip in-game after hovering over them. All options are saved after closing the GUI including the output slot.

- ![Blue](https://via.placeholder.com/50x15/0000ff/000000.png?text=+) Blue text box represents a **local path to the model file**. The path can contain quotes when copied from Windows context menu - Shift + right-click on a .obj file and Copy as path option. It must be a valid path and can contain spaces. I only tested it on Windows yet, if you have any issues on MacOS or Linux based systems, let me know. Both backslash and regular slash work. Example: `C:\Models\Obj\pillar\pillar.obj`

- ![Red](https://via.placeholder.com/50x15/ff0000/000000.png?text=+) Red button lets you select any available block as a **base block** for the structure. All blocks can be selected even in survival mode. However, you will still need enough materials to build the structure.

- ![Green](https://via.placeholder.com/50x15/00ff00/000000.png?text=+) Green text box represents a **local path to the texture file**. The path can contain quotes when copied from Windows context menu - Shift + right-click on a texture file and Copy as path option. Example: `C:\Models\Obj\pillar\pillarTex.BMP`

- ![Cyan](https://via.placeholder.com/50x15/00ffff/000000.png?text=+) Cyan box lets you select the **grid size** (from available ones) to be used. Default is `16`.

- ![Orange](https://via.placeholder.com/50x15/ff7f00/000000.png?text=+) Orange box defines the **precision** to use in the conversion. Lower values mean higher precision - smoother-looking surface and fewer 'missing' tiles. Default is `0.05`, values below `0.01` do not have any noticeable effect. (*Programming stuff, not important for a consumer*) The algorithm doesn't check if a tile should be registered and added to the structure but rather slices every triangle of a model into several lines. The precision argument is used to determine the interval of slices per the length of 1 in the final scaled model.

- ![Magenta](https://via.placeholder.com/50x15/ff00ff/000000.png?text=+) Magenta box defines the **maximum size** of the imported model. This value is the number of tiles on the longest side of this model. Example: importing a dog model, `1 meter high`, `2 meters long`, and `0.5 meters thick` (in a 3D modeling app) with grid size `16` and a maximum size of `160` tiles will result in a structure in a shape of a dog, that is `80 tiles`/5 vanilla blocks high, `160 tiles`/10 blocks long and `40 tiles`/2.5 blocks thick.

- ![Yellow](https://via.placeholder.com/50x15/ffff00/000000.png?text=+) Yellow button will start the importing process. You can freely close the GUI and come back later. When the conversion finishes, the result will be automatically sent to the server (singleplayer is also a local server) and appear in the output slot. You must be online and the 3D Importer must be in a loaded chunk to work properly of course. However, it shouldn't be a problem as it doesn't take much time to import a model with high precision and large size.

- ![Purple](https://via.placeholder.com/50x15/7f00ff/000000.png?text=+) Purple slot is the output slot for the final structure blueprint. In survival, it is required to have a blueprint item in this slot for a successful import. This slot can hold any item. While working in creative mode, anything in this slot gets rewritten to output blueprint.

#### Tick boxes
 - `Use .mtl File` option will gray out the texture box and use materials (textures and colors) declared in the .mtl file linked in the .obj file

As a default, `Use Texture` is ticked. `Use color` has a bit different view:

![GUIColor](https://i.imgur.com/yxuTeVX.png)

Using this option enables you to 'paint' the whole model in a single color. When using different base blocks than dyeable ones eg. granite, clear white color will make the output tiles have the same texture color as the original.

## Dedicated servers

This mod works on dedicated servers as well. Both client and server have to have this mod installed to work. All paths (model/texture/mtl) are local to the **client**. If you want to import a model to a dedicated server world, use your local paths and filesystem.

<u>**!!IMPORTANT!!**<u>

There is currently no limit to how large the structure NBT can be. This can lead to a 'corruption' of player data-file or even a whole chunk! Be reasonable and do not import large structures (max size of 1000+) on a server. To be more specific, Minecraft network manager is unable to transfer a packet that big, so it will instantly disconnect that player. The player data-file can be fixed by removing the blueprint with an insane amount of tiles manually using NBT Explorer or similar application. The placed structure can be removed with MCEdit or similar application. In both cases loading the world in single-player works flawlessly.

<u>**!!IMPORTANT!!**<u>

## Additional Info

LittleTiles has introduced a maxAllowedDensity option in config recently. This option defaults to `2048` tiles per block. Little 3D Importer likes to do more than that often. If you cannot place a structure from Importer with message `Only n tiles are allowed in block` (where `n` defaults to 2048 but can be different) consider increasing this number or import less dense structures (bigger grid). Higher density can eat vast amount of CPU power for rendering.