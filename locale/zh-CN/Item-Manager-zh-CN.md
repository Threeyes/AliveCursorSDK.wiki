# Item Manager
单击顶部菜单按钮`Alive Cursor/Item Manager`可以打开打开`Item Manager`窗口，在这里可管理所有Item的信息。它有以下面板: 

## 创建面板
在`New Item Name`输入框中键入新Item的名称，然后点击`Create`按钮，程序将在`Assets/Items`目录下创建同名的文件夹以存储Item相关资源。

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180025100-44118db6-1425-41ae-b7f1-bf059da3dd85.png)

## 信息面板
这个面板用于设置Item信息。确保这些内容都设置完善，这样用户才能更好地了解你的Item。

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180029386-4e7329df-a3fa-45a6-bc80-fe8990ac0961.png)

## 编辑面板
这个面板用于[编辑Item](3.-Edit-item). 

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180031299-77fb1a10-279e-42df-acb0-32df06202d9a.png)

## 打包面板
这个面板用于[打包Item](4.-Build-item). 

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180031794-ae95fe93-6efa-49a9-8c3a-cd78f3bffd3a.png)

## 上传面板
这个面板用于[上传Item](5.-Upload-item)到W orkshop. 

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180032147-080491a1-7298-40a2-8c75-6fda4b6581d8.png)

# 注意

Item文件夹：
* Item使用的所有自定义资源应放在此文件夹内（如模型、贴图、脚本），否则这些资源会无法导出（Unity默认资源或第三方插件内置资源除外）。

Item名称:
* 不能为空；
* 不能以空字符开头；
* 不能包含任意无效的文件名字符。

Item预览图：
* 预览图必须设置才能正常打包；
* 如果你选择的预览图存储在项目文件夹外部，它将被克隆到`[Item根目录]/Datas`文件夹中；
* 可以点击`Create Screenshot`按键创建截图，或者使用[ShareX](https://store.steampowered.com/app/400040/ShareX/)或[Captura](https://github.com/MathewSachin/Captura)录制Gif文件；
* 预览图只支持jpg、jpeg、png及gif小写后缀的文件；
* 文件大小不应大于1024KB，你可以使用[ezgif.com](https://ezgif.com/optimize)网站免费压缩gif文件。