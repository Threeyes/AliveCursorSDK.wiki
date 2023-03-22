# Item Manager
Click top menu button `Alive Cursor/Item Manager` to open the `Item Manager` window, here you can manage information for all items. It has the following panel: 

## Create Panel
Type in the desire item name in `New Item Name` textfield, then press `Create` button, a new folder with the input name will be created under `Assets/Items` folder.

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180025100-44118db6-1425-41ae-b7f1-bf059da3dd85.png)

## Info Panel
Here you can setup item's info, make sure these fields are properly set so that the users can easily know what your mod is about.

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180029386-4e7329df-a3fa-45a6-bc80-fe8990ac0961.png)

## Edit Panel
This panel is about [edit item](3.-Edit-item). 

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180031299-77fb1a10-279e-42df-acb0-32df06202d9a.png)

## Build Panel
This panel is about [build item](4.-Build-item). 

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180031794-ae95fe93-6efa-49a9-8c3a-cd78f3bffd3a.png)

## Upload Panel
This panel is about [upload item](5.-Upload-item) to workshop. 

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180032147-080491a1-7298-40a2-8c75-6fda4b6581d8.png)

# Note

Item folder:
* Should contain all custom assets of this item (Models, textures, scripts, etc.), or else the assets will be missing after exported (Unless they are Unity's default assets or Third-Party Plugins's built-in assets).

Item name:
* Should not be empty (Duh!).
* Should not start with empty character.
* Can't contain any illegal filename characters. 

Item preview file:
* You need to setup preview before build item.
* If you select an image asset that is not part of the project, it will get cloned into `[ItemRootFolder]/Datas` folder.
* You can click `Create Screenshot` button to capture screenshot, or use [ShareX](https://store.steampowered.com/app/400040/ShareX/) or [Captura](https://github.com/MathewSachin/Captura) to record gif files.
* Only jpg, jpeg, png and gif with **lowercase** extension is supported.
* File size should be lower than 1024KB, you can optimize gif files on [ezgif.com](https://ezgif.com/optimize).