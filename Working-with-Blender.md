Importing exported Minecraft models into Blender is very easy and straightforward, yet if you want your models to look just like in Minecraft, there are some problems.
 - Blender uses linear interpolation for textures by default on all imported models. This results in blurry textures since Minecraft's texture resolution is very small.

 - Blender also has problems with transparent/translucent textures not working instantly after importing a model.

 - Another issue with translucent blocks is backface culling. This method, which is in Minecraft used on almost all transparent and translucent blocks, is not enabled by default in Blender and has to be added for each material manually.

 - Blender has a small problem with duplicate faces - two or more faces with the exact same vertices. Generally, Blender keeps just one face, unless these faces belong to different objects.

## Texture rendering problems
For the first 3 problems I setup a python script for Blender that will make all textures in the scene use `Closest` interpolation method so the textures will be sharp and not blurry. This script will also enable transparency and backface culling for all materials in the scene. Use this script only once after importing all Minecraft related models. Running it multiple times will not break anything, but will create redundant nodes in Shader Editor. Running this script on any material/model that is not an .obj file import from Minecraft can break it. This script works on the latest version of Blender - 3.4.1 at the time of writing. You can find the script here: https://gist.github.com/Timardo/8d6698af37367edde230822e465bdf9d

### Before using the script
![Before](https://i.imgur.com/z4M9flh.png)

### After using the script
![After](https://i.imgur.com/WAYMUk0.png)

## Blender removing faces problem
The fourth problem can be fixed by using the `Split by Group` option in `Geometry` category when importing a .obj file. This option is only available in the legacy Wavefront .obj importer on newer versions of Blender. Not using this option can result in missing faces between blocks. Note that this will create **A TON** of separate objects. You may want to group them back immediately. If your build does not contain transparent/translucent blocks, you can ignore it.

### Imported without Split by Group option
![No Split](https://i.imgur.com/WwTeOf9.png)

### Imported with Split by Group option
![Split](https://i.imgur.com/OcUj38E.png)

## Other problems
Even after these fixes Blender is not perfect. Sometimes translucent blocks with identical faces touching other blocks will make the whole face translucent as seen below. I will try to fix this problem during exporting in the future.

![Face Problem](https://i.imgur.com/TZfOtPx.png)