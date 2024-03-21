# 创建Item场景
点击`Item Manager`窗口的`Create Scene`按钮，会弹出来一个`Select Template`窗口，这里提供了常用的Item模板场景，任选一个然后点击`Create`按键，一个新的`Entry.unity`场景文件及相关资源将会被克隆并存储在`[Item根目录]/Scenes`目录下。

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180113936-758112c6-e383-4e58-9c79-f1889675e8d5.png)

一旦场景创建完成，你可以点击`Item Manager`窗口的`Edit Scene`来重新打开它。

# 编辑Item场景
在Hierarchy窗口，你可以看到以下两个场景:

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180242243-8f117a34-deb0-4fde-b1ba-82b29639ad21.png)

## AliveCursorHub_Simulator场景

该场景模拟了运行时环境，因此你不需要打包Item也可以进行测试。如果找不到该场景，你可以点击菜单的`Alive Cursor/Add Simulator Scene`按钮叠加打开该场景。

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180121665-32308e9c-54f3-45d8-b037-2775ceeff735.png)

注意该场景资源默认存储在`只读`的Pacakge文件夹下，你需要先在`PacakgeManager`窗口[导入或更新](1。-Setup-SDK)相关的`Simulator`资源才能正常打开。

以下是该场景中较为重要的游戏对象介绍，如果你觉得无聊可以跳过这一段:

### SystemManager Group （处理系统数据及事件）

* **SystemAudioManager**: 进行系统音频采样，主要用于音频可视化。该物体有一个`AudioSource`组件，你可以设置不同的音频源进行调试。此外如果你想在运行时播放/暂停音频，可以单击Hierarchy窗口中该物体右侧的开关UI进行切换。

* **SystemInputManager**: 管理系统输入。

* **SystemCursorManager**: 管理系统光标的外形及位置信息。

### SettingManager Group (处理用户设置)

* **CommonSettingManager**: 管理躁动光标的通用设置（如光标大小或状态设置）。当程序运行后，如果你更改了`AC_CommonSettingManagerSimulator`组件的相关字段，那么程序将会发送对应的事件。

### CursorManager Group (处理程序数据及事件)

* **EnvironmentManager**: 管理相机及环境设置。

* **PostProcessingManager**: 管理PostProcessing设置。

* **TransformManager**: 管理光标变换。

* **StateManager**: 管理光标状态。在`AC_StateManagerSimulator`组件有一个`[Debug]`折叠菜单，里面有便于测试状态的相关字段。

* **SceneManager**: 管理场景变换。

### AssistantManager
该物体组主要辅助你按照规范摆放Item，以及通过UGUI显示光标状态，你可以通过修改`Assets/Resources/Threeyes/SteamworksEditorSetting.asset`配置文件来开关其辅助功能。默认它会使用Gizmo显示光标的默认原点以及边界:

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180350007-1be6bea9-72da-41bc-b3b0-5401e710603c.png)

## Entry 场景
该场景包含了Item的模型以及逻辑。

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/20240319171636.png)

### 游戏对象及组件
该场景可能包含以下游戏对象:

**AliveCursor** `[必要]`:控制光标的行为，光标所用模型(如光标指针)可以作为其子对象。它有以下组件:
* AC_AliveCursor`[必要]`: 标记该物体为AliveCursor单例。
* AC_DefaultTransformController (或AC_TransformControllerBase的子类) `[可选]`:复写AliveCursor的移动行为。
* AC_DefaultStateController (或AC_StateControllerBase的子类) `[可选]`:复写AliveCursor在不同状态的行为。

**EnvironmentController** `[可选]`:管理环境设置。它有以下组件:
* AC_DefaultEnvironmentController (或AC_EnvironmentControllerBase的子类) `[必要]`: 复写环境设置(如灯光、天空盒或反射)。

**PostProcessingController** `[可选]`: 管理PostProcessing设置。它有以下组件:
* AC_DefaultPostProcessingController (或AC_PostProcessingControllerBase的子类) `[必要]`: 复写PostProcessing设置。

**PD Group** `[可选]`: 如果你想为用户提供可配置/存储的数据，你需要在该物体下增加带指定PersistentData组件的子物体:

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180240805-162a71e1-d93d-4f93-8669-b3beebd9617e.png)