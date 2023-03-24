
# 第三方插件
SDK集成了由其他开发者及UNity官方提供的第三方插件，你可以在`Packages/AliveCursorSDK/Threeyes/Plugins`目录或`PackageManager`窗口中找到它们，以下是清单:
* **[DoTween](https://github.com/Demigiant/dotween)**: _C#动画引擎。_
* **[SplineMesh](https://github.com/methusalah/SplineMesh)**: _使用贝塞尔曲线实时创建曲线内容。_
* **[Deform](https://github.com/keenanwoodall/Deform)**: _功能齐全的变形器系统。_
* **[UIEffect](https://github.com/mob-sakai/UIEffect)**: _UGUI元素特效组件。_
* **[UnityBezierSolution](https://github.com/yasirkula/UnityBezierSolution)**: _贝塞尔样条曲线解决方案（如以恒定速度/时间移动样条曲线）。_
* **[Zibra Liquids(Free)](https://github.com/ZibraAI/com.zibra.liquids-free)**: _基于GPU的跨平台实时流体物理模拟和渲染插件。_
* **[2D Animation](https://docs.unity3d.com/Packages/com.unity.2d.animation@7.0/manual/index.html)**: _为使用Sprite的骨骼动画提供了所有必要的工具。_
* **[Animation Rigging](https://docs.unity3d.com/Packages/com.unity.animation.rigging@1.1/manual/index.html)**: _使用Unity Animation C# Jobs的动画工具包。_
* **[ProBuilder](https://docs.unity3d.com/Packages/com.unity.probuilder@5.0/manual/index.html)**: _在Unity中构建、编辑和纹理自定义几何体。_
* **[Shader Graph](https://docs.unity3d.com/Packages/com.unity.shadergraph@12.1/manual/index.html)**: _可视化着色器编辑工具。_
* **[TextMeshPro](https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.0/manual/index.html)**: _Unity的最终文本解决方案。_
>* 注意: TextMeshPro内置的`LiberationSans`字库不支持特定字符（如中文），因此建议各位使用`Packages/AliveCursorSDK/Threeyes/Plugins/TextMesh Pro`目录下的`NotoSansSC`字库代替，该字库更为完善。
* **[Timeline](https://docs.unity3d.com/Packages/com.unity.timeline@1.6/manual/index.html)**: _创建电影内容、游戏播放序列、音频序列和复杂粒子效果。_
* **[Visual Effect Graph](https://docs.unity3d.com/Packages/com.unity.visualeffectgraph@12.1/manual/index.html)**: _基于节点的可视化效果编辑器，它允许你编写直接在GPU上模拟的下一代视觉效果。_
>* 参考项目: [VisualEffectGraph-Samples](https://github.com/Unity-Technologies/VisualEffectGraph-Samples)及[SpaceshipDemo](https://github.com/Unity-Technologies/SpaceshipDemo)。
* **[Visual Scripting](https://docs.unity3d.com/Packages/com.unity.visualscripting@1.7/manual/index.html)**: _与UnReal的蓝图类似的可视化脚本编辑器。_

**注意**：我为了使这个项目更有意思，会不断添加新的插件，所以如果你知道其他优秀的插件，请随时联系我，我会尽量测试并将它们添加到最新的SDK版本中，只要它们：
* 功能优秀，文档齐全；
* 通过git/upm发布，并且提供了免费开源的许可，并遵循[Unity自定义Pacakge规则](https://docs.unity3d.com/Manual/CustomPackages.html)。
