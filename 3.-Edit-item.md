# Create Item Scene
Click `Create Scene` button in `Item Manager` window, a new `Select Template` window will popup, here are some template scenes. Select the desire one then click `Create`, an `Entry.unity` scene file will be created under `[ItemRootFolder]/Scenes` folder.

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180113936-758112c6-e383-4e58-9c79-f1889675e8d5.png)

Once you had created scene for this item, you can click `Edit Scene` button in `Item Manager` window to reopen it at anytime.

# Edit Item Scene
In Hierarchy window, you can see the following two scenes:

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180242243-8f117a34-deb0-4fde-b1ba-82b29639ad21.png)

## AliveCursorHub_Simulator scene

This scene simulate the runtime environment, so that you can run some test without building the mod. You can add this scene manually via top menu button `Alive Cursor/Add Simulator Scene`.

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180121665-32308e9c-54f3-45d8-b037-2775ceeff735.png)

Note that this scene asset is located in `readonly` Pacakge folder by default, you need to [import or update](1.-Setup-SDK) `Simulator` assets in `PacakgeManager` Window first.

Here's some important gameobjects in this scene (you can skip this part if you feel bored):

### SystemManager Group (Deal with system data and event)

* **SystemAudioManager**: sample system input audio, mainly for audio visualization.These's a `AudioSource` attached to this gameobject, set the clip to your favoite one for audio testing. If your want to play/pause the clip at runtime, use left/right mouse button to click the toggle in hierarchy.

* **SystemInputManager**: manage system Mouse/ Key input info.

* **SystemCursorManager**: manage system cursor's appearance and positon info.

### SettingManager Group (Deal with user settings)

* **CommonSettingManager**: manage AliveCursor app's common setting (eg: size or state change). When game start, if you change config's field in `AC_CommonSettingManagerSimulator` component, the relate value changed event will be sent. You can use this feature to test cursor size or state change etc.

### CursorManager Group (Deal with project data and event)

* **EnvironmentManager**: manage camera and environment setting.

* **PostProcessingManager**: manage PostProcessing setting.

* **TransformManager**: manage cursor movement.

* **StateManager**: manage cursor state change. In `AC_StateManagerSimulator` component, there is a `[Debug]` foldout, you can set if the cursor should stay active, or if you can change state by clicking the related number keys.

* **SceneManager**: manage scene changed.

### AssistantManager
This manager help you place item as per specifications, also display infos about cursor using UGUI, you can toggle it's feature in `Assets/Resources/Threeyes/AliveCursorSDKSetting.asset` config file. By default it will display the border and hotspot of cursor via Gizmo, normally your cursor content should fit in this area：

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180350007-1be6bea9-72da-41bc-b3b0-5401e710603c.png)

You can toggle this feature in `Assets/Resources/Threeyes/AliveCursorSDKSetting.asset` config file.

## Entry scene
This scene contain your item's models and scripts.

### Gameobjects and Components
Here's some gameobjects might be in this scene:

**AliveCursor** `[Required]`: control cursor's behaviour, The model of this cursor(eg: cursor pointer) can be the child of this gameobject. It has the following component:
* AC_AliveCursor`[Required]`: mark this gameobject as AliveCursor instance.
* AC_DefaultTransformController (Or custom subclass of AC_TransformControllerBase) `[Optional]`: override AliveCursor's movement.
* AC_DefaultStateController (Or custom subclass of AC_StateControllerBase) `[Optional]`: override  AliveCursor's behaviour on different state.

**EnvironmentController** `[Optional]`: manage Environment setting. It has the following component:
* AC_DefaultEnvironmentController (Or custom subclass of AC_EnvironmentControllerBase) `[Required]`: override Environment settings (eg: lighting, skybox or reflection).

**PostProcessingController** `[Optional]`: manage PostProcessing setting. It has the following component:
* AC_DefaultPostProcessingController (Or custom subclass of AC_PostProcessingControllerBase) `[Required]`: override PostProcessing settings.

**PD Group** `[Optional]`: If you want to provide configable data for user to tweak& save, you should create a child gameobject of this gameobject with specify PersistentData component and setup the require fields (eg: Key, Event callback, dataOption) like this:

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180240805-162a71e1-d93d-4f93-8669-b3beebd9617e.png)

# SDK
This SDK provide some excellent features to simplify your development process.

## Share Assets
SDK provided some share assets like prefabs, configs or textures. You can find these assets under `Packages/AliveCursorSDK/Threeyes/ShareAssets` folder:

![image](https://github.com/Threeyes/AliveCursorSDK/wiki/images/180972252-ef51b116-3d47-400f-950f-75235aeb85c9.png)

**PS**: These assets are readonly, meaning that any change to these file will not save after built (Except prefab because it get saved in scene file).

## Modules

**EventPlayer**: This module will help you visual reorder, reorganize or deactive events, and execute them at desire time. You can open `PackageManager` window and import `AliveCursorSDK/EventPlayer` samples for more detail. EventPlayer is one of my plugins published on [AssetStore](https://assetstore.unity.com/packages/tools/visual-scripting/event-player-116731), it has become relatively stable and easy to use. 

**Action**: This module provdie some common action such as position tweening or value tweening, You can open `PackageManager` window and import `AliveCursorSKD/Action` samples for more detail. To use these module, you should create a specify `SOAction` asset, then create a gameobject with `EventPlayer_SOAction/AC_XXXBehaviour` Component using this asset. These actions are stored as asset file, so they have the following advantages:
* Any runtime changes on editor mode will be saved.
* You can share the same action asset across scenes.
* You can use `ActionModifier_XXX` component to modify the output value.
* You can expose the action asset to user via `PersistentData_SO` component.

**AC_XXXBehaviour**:  This module listen to specify callback and invoke related UnityEvent&Action:
* **AC_CursorInputBehaviour/AC_CursorInputBehaviourCollection**: Listen to Mouse/Key input callback.
* **AC_CursorStateBehaviour/AC_CursorStateBehaviourCollection**: Listen to cursor state changed callback.
* **AC_CursorAppearanceBehaviour/AC_CursorAppearanceBehaviourCollection**: Listen to system cursor appearance changed callback.

**PersistentData_XXX**: This module expose object fields to user, allowing them to tweak&save&share personal favorite configs. To use these module, you should create a gameobject with `PersistentData_XXX` component and setup the require fields (eg: Key, Event callback, dataOption), and place it under`PD Group` gameobject (Create one if not exists).

## Third-Party Plugins
These's are some popular plugins in the project which are provided by other Unity developers or Unity Technologies, you can find them in `Packages/AliveCursorSDK/Threeyes/Plugins` folder or `PackageManager` Window. Here's the list:
* **[DoTween](https://github.com/Demigiant/dotween)**: _A Unity C# animation engine._
* **[SplineMesh](https://github.com/methusalah/SplineMesh)**: _A Unity plugin to create curved content in real-time with bézier curves._
* **[Deform](https://github.com/keenanwoodall/Deform)**: _A fully-featured deformer system for Unity._
* **[UIEffect](https://github.com/mob-sakai/UIEffect)**: _UIEffect is an effect component for uGUI element in Unity._
* **[UnityBezierSolution](https://github.com/yasirkula/UnityBezierSolution)**: _A bezier spline solution for Unity 3D with some utility functions (like travelling the spline with constant speed/time)._
* **[Zibra Liquids(Free)](https://github.com/ZibraAI/com.zibra.liquids-free)**: _A cross-platform GPU-based plugin for real-time fluid physics simulation and rendering._
* **[2D Animation](https://docs.unity3d.com/Packages/com.unity.2d.animation@7.0/manual/index.html)**: _2D Animation provides all the necessary tooling and runtime components for skeletal animation using Sprites._
* **[Animation Rigging](https://docs.unity3d.com/Packages/com.unity.animation.rigging@1.1/manual/index.html)**: _Animation Rigging toolkit using Unity's Animation C# Jobs._
* **[ProBuilder](https://docs.unity3d.com/Packages/com.unity.probuilder@5.0/manual/index.html)**: _Build, edit, and texture custom geometry in Unity. Use ProBuilder for in-scene level design, prototyping, collision meshes, all with on-the-fly play-testing._
* **[Shader Graph](https://docs.unity3d.com/Packages/com.unity.shadergraph@12.1/manual/index.html)**: _The Shader Graph package adds a visual Shader editing tool to Unity. You can use this tool to create Shaders in a visual way instead of writing code._
* **[TextMeshPro](https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.0/manual/index.html)**: _TextMeshPro is the ultimate text solution for Unity. It's the perfect replacement for Unity's UI Text and the legacy Text Mesh._
>* PS: TextMeshPro's builtin `LiberationSans` font doesn't support specify characters (eg: chinese), It's recommend to use `NotoSansSC` font under  `Packages/AliveCursorSDK/Threeyes/Plugins/TextMesh Pro` folder instead.
* **[Timeline](https://docs.unity3d.com/Packages/com.unity.timeline@1.6/manual/index.html)**: _Create cinematic content, game-play sequences, audio sequences, and complex particle effects._
* **[Visual Effect Graph](https://docs.unity3d.com/Packages/com.unity.visualeffectgraph@12.1/manual/index.html)**: _The Visual Effect Graph is a node based visual effect editor. It allows you to author next generation visual effects that Unity simulates directly on the GPU._
>* Sample project: [VisualEffectGraph-Samples](https://github.com/Unity-Technologies/VisualEffectGraph-Samples) and [SpaceshipDemo](https://github.com/Unity-Technologies/SpaceshipDemo).
* **[Visual Scripting](https://docs.unity3d.com/Packages/com.unity.visualscripting@1.7/manual/index.html)**: _Visual scripting is a workflow that uses visual, node-based graphs to design behaviors rather than write lines of C# script._

**PS**: I try to add different kind of plugins to make this project even more interesting, so if you know about other excellent plugins, feel free to contact me, I will try to test&add them to the latest SDK version if they are:
* Well-Designed& Well–Documented.
* Published in git/upm with free&open source license, following the rule of [Unity Custom Pacakge](https://docs.unity3d.com/Manual/CustomPackages.html).

# Scripting
You can write you own code just like other unity project.

## Access to Manager Instance
You can access different kind of manager instance via AC_ManagerHolder:
```c#
public static class AC_ManagerHolder
{
    //——System——
    public static IAC_SystemCursorManager SystemCursorManager { get; internal set; }
    public static IAC_SystemInputManager SystemInputManager { get; internal set; }
    public static IAC_SystemAudioManager SystemAudioManager { get; internal set; }
    public static IAC_SystemLogManager SystemLogManager { get; internal set; }

    //——Setting——
    public static IAC_CommonSettingManager CommonSettingManager { get; internal set; }

    //——Cursor——
    public static IAC_SceneManager SceneManager { get; internal set; }
    public static IAC_EnvironmentManager EnvironmentManager { get; internal set; }
    public static IAC_TransformManager TransformManager { get; internal set; }
    public static IAC_StateManager StateManager { get; internal set; }
}
```

## Interfaces
You can receive callback by inheric from the following interfaces:

* IAC_Manager_ModInitHandler: Called when `mod scene inited/deinited`.
* IAC_CursorState_ChangedHandler: Called when `cursor state changed`.
* IAC_CommonSetting_XXXHandler: Called when `cursor setting changed`.
* IAC_SystemAudio_XXXDataChangedHandler: Called when `system audio data changed`.
* IAC_SystemCursor_AppearanceChangedHandler: Called when `system cursor's appeanance changed (eg: activation state/cursor type)`.
* IAC_SystemInput_MouseXXXHandler: Called when `system mouse input event occured`.
* IAC_SystemWindow_ChangedHandler: Called when `active system display's state changed(eg: resolution changed or display changed)`.


## Restrictions
For security reasons, some scripts are not allow to included in mods:

**Assembly**：
* UnityEditor
* Mono.Cecil

**Namespace**：
* System.IO.*
* UnityEngine.SceneManagement.*

**Type**：
* System.AppDomain
* System.Threading.Process
* UnityEngine.Input
* Threeyes.IO.FileIO
* Threeyes.External.ExternalResources
* PathTool

**Member**：
* UnityEngine.Application.Quit

### Note
* Custom script inherit from `ScriptableObject` is not supported, any references to these objects will resolve to null after built.
* You can check out my [AliveCursor_ModUploader](https://github.com/Threeyes/AliveCursor_ModUploader) sample project for better understanding.
