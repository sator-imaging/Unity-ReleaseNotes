# Unity 6000.3.31f1 LTS
发布于 2026年12月17日 星期四 11:29:48 GMT  
https://unity.com/releases/editor/whats-new/6000.3.31f1

# 6000.3.31f1 中的已知问题

- `内容构建`: 在启用“优化网格数据”时，Addressables 构建中其材质所需的网格顶点数据会被移除
    ([UUM-167223](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-167223))

- `多人游戏第一人称/第三人称模板`: 在使用多人FPS模板的项目中进入“播放”模式时，memcpy操作会导致崩溃
    ([UUM-151778](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-151778))

- `SRP Foundation`: 物理旋转设备时，Logcat 和控制台会记录与 RenderPass 相关的 Android 错误
    ([UUM-157974](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-157974))



# 6000.3.31f1 发布说明

## 功能

- `包管理器`: 在“项目设置”中新增了“封闭网络环境”设置，允许拥有“包可绕过授权”权限的用户关闭包签名验证。

- `包管理器`: 现在可从“包管理器”窗口安装 Asset Store 中已弃用的 UPM 包版本。

- `包管理器`: 当封闭网络用户启用“封闭网络专属”项目设置以禁用包的信任提示时，所有包均被视为“不受信任”。



## API 变更

- `编辑器`: 新增：添加了 SystemInfo.currentSwapChainPreTransform 方法，用于暴露 UNITY_DISPLAY_ORIENTATION_PRETRANSFORM 的值。
    (UUM-154867)



## 修复

- `辅助功能`: 修复了一个问题：使用 GameActivity 入口点和辅助功能模块的 Android 应用在启动时被移至后台时，可能会停止响应（ANR）。
    ([UUM-162994](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162994))

- `Android`: 修复了在使用 OpenGLES 时，尝试向已弃用的辅助显示屏输出画面会导致三星 Exynos 设备崩溃的问题。
    ([UUM-163428](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163428))

- `Android`: 将 OpenJDK 从 17.0.21+9 更新至 17.0.21.1+2，以修复 Java4Shell 漏洞（CVE-2026-114938）。
    ([UUM-162242](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162242))

- `Animation`: 修复了当旧版动画片段中包含一个属性名称为空或未知的 Transform 曲线时，AnimationClip.SampleAnimation 发生的崩溃问题。
    ([UUM-161382](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161382))

- `动画`: 修复了当 PlayableGraph 中使用的模型动画片段被重新导入后又被删除时，编辑器会崩溃的问题。
    ([UUM-164354](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164354))

- `资源管道`: 修复了在导入资源时，若在“打开文件失败”对话框中选择“取消”会导致崩溃的问题。
    ([UUM-160151](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160151))

- `资源管道`: 修复了当项目中的 \[InitializeOnLoadMethod\] 调用 AssetDatabase.CreateAsset 方法中调用 AssetDatabase 时，独立分析器会在启动时崩溃。
    ([UUM-162082](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162082))

- `DX12`: 修复了 D3D12 设备过滤器检查器的问题，当检查器窗口较窄时，“性能与功能指标”标题栏不再超出其所在区域。
    ([UUM-155240](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-155240))

- `编辑器`: 使用已签名的 netcorerun 二进制文件。
    ([UUM-163604](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163604))

- `图形处理`: 由 `ObjectDispatcher` 跟踪组件的激活/停用状态。
    ([UUM-145787](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-145787))

- `Graphics`: 确保 GPU 皮肤处理的中间缓冲区位于 GPU 内存中，以提升独立 GPU 的性能。
    ([UUM-132599](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-132599))

- `Graphics`: 修复了在渲染调试器中启用 Mipmap Streaming 调试视图会修改材质的问题，该问题导致在保存项目时出现关于不可变包资源被修改的警告。
    ([UUM-161534](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161534))

- `Graphics`: 修复了当 MSAA 自动解析为后缓冲区且该功能不受支持时，GLES 渲染通道失败的问题。
    (UUM-152645)

- `Graphics`: 修复了使用 Vulkan 将应用置于后台时，UI 线程出现数秒卡顿的问题，该问题由表面未被释放以及 `surfaceDestroyed` 方法在等待引擎回调所导致。
    ([UUM-149425](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-149425))

- `输入系统`: 修复了在使用输入系统的项目中，通过快捷方式启动 Windows 编辑器和播放器时，程序在启动时卡死的问题。
    ([UUM-161892](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161892))

- `Linux`: 修复了当编辑器使用软件 OpenGL 渲染（Mesa llvmpipe）时，关闭编辑器窗口后可能发生的崩溃问题。
    (UUM-162541)

- `多人游戏`: 修复了当多人游戏模式中的虚拟玩家处于活动状态时，进入“播放”模式会打包所有精灵图集的问题，即使“精灵图集模式”已设置为仅在构建时打包。

- `多人游戏`: 修复了在选中了处于活动状态的“播放模式”场景后重启编辑器时，`PlayModeUserSettings` 可能抛出错误的问题。
    (UUM-126255)

- `网络`: 修复了在离线期间主机名解析失败的情况下，网络连接恢复后，UnityWebRequest 可能因“无法解析目标主机”而失败长达 30 秒的问题。
    ([UUM-163141](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163141))

- `包管理器`: 当导出窗口重新打开并包含新资源时，会刷新所选内容。
    ([UUM-161369](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161369))

- `包管理器`: 修复了当同一台机器上的多个 Unity 实例同时使用包管理器时，包列表请求可能会将第三方注册表中的包报告为未安装，或将其遗漏的问题。
    (UUM-156508)

- `物理引擎`: 修复了当 `Physics.ContactModifyEvent` 忽略碰撞中部分（而非全部）接触点时，在“单向”或“双向”摩擦条件下发生的崩溃问题。
    ([UUM-161320](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161320))

- `物理`: 修复了在设置 MeshCollider.convex 时，已禁用的 MeshCollider 组件可能会重新进入模拟范围的问题。
    ([UUM-163089](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163089))

- `脚本`: 修复了在 ExecutionContext.SuppressFlow 代码块内调用带有可取消 CancellationToken 的 Awaitable 方法时抛出 InvalidOperationException 的问题。
    ([UUM-162760](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162760))

- `搜索`: 修复了在项目中对不透明的 Color 字段执行“搜索相同属性值”操作时未返回任何结果的问题。
    ([UUM-163396](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163396))

- `Security`: 修复了内存分配失败时，HarfBuzz 中因空指针解引用导致的文本整形潜在崩溃问题。
    (UUM-153188)

- `Shadergraph`: 修复了 UI Toolkit 着色器图中，进入“播放”模式后节点预览不再渲染的问题。
    ([UUM-163950](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163950))

- `着色器`: 修复了在撤销父变体上着色器关键字属性更改后，子材质变体仍会保留该关键字启用状态的问题。
    ([UUM-161506](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161506))

- `SRP Core`: 修复了当 targetTexture 切换为不同尺寸时，后处理输出被裁剪的问题。
    ([UUM-145833](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-145833))

- `SRP Core`: 修复了在多选不同模式的体积时，体积检查器模式字段显示单一数值而非混合值的破折号的问题。
    ([UUM-163671](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163671))

- `Text`: 修复了存储在包中的动态字体资源，当其动态数据被设置为在构建时清除时，其图集和字形数据仍会保留在播放器构建中。
    ([UUM-153199](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153199))

- `TextCore`: 修复了当 FontAsset.CreateFontAsset 从字体文件路径创建字体资源时，会记录“无法加载字体样式”警告的问题。
    (UUM-163347)

- `TextMeshPro`: 修复了当字体资源中没有粗体字形时，在域名重新加载后，采用粗体样式显示的 TextMeshPro 文本会将“溢出”模式从“省略号”切换为“截断”，并记录警告的问题。
    ([UUM-133951](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-133951))

- `uGUI`: 修复了当对象在某帧被重新关联到另一个 Canvas 时，CanvasRenderer.absoluteDepth 和 Graphic.depth 返回 -1，且光线投射无法命中该 Graphic 的问题。
    ([UUM-159099](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159099))

- `UI Toolkit`: 修复了每次渲染 SVG 缩略图时图形内存都会增长的问题，这在为数千个 SVG 文件生成缩略图时可能会耗尽内存。
    (UUM-162582)

- `UI Toolkit`: 修复了在导入 SVG 时，当更具体的 CSS 规则使用了不同的选择器类型，系统会应用较不具体的规则，并且会忽略诸如 rect\#id 或 .a.b 之类的复合选择器的问题。
    ([UUM-163436](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163436))

- `UI Toolkit`: 修复了 SVG 导入功能忽略使用 SVG 2 的 href 属性编写的引用，这导致 use 元素、图像和继承的渐变无法渲染。
    ([UUM-163393](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163393))

- `UI Toolkit`: 修复了 SVG 导入时会无提示地省略紧跟在无选择器规则后面的样式规则的问题。
    ([UUM-163441](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163441))

- `UI Toolkit`: 修复了 `PopupMenuSimulator` 未能拦截 `ToolbarMenu` 的菜单的问题，因此测试期间打开的是原生菜单而非模拟菜单。
    (UUM-130785)

- `URP`: 修复了当像素级精确相机（Pixel Perfect Camera）覆盖投影设置时，相机检查器（Camera Inspector）中显示的消息中的拼写错误。
    ([UUM-161661](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161661))

- `URP`: 修复了当摄像机渲染到渲染纹理且渲染比例非 1 时，正向+点光源在瓷砖状块中缺失或被截断的问题。
    ([UUM-160869](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160869))

- `视频`: 在 Windows 系统上，对于带有容器裁剪的 H.264 或 H.265 视频片段，VideoClip.width 和 VideoClip.height 现报告完整的编码尺寸。 该行为现已与 OSX 保持一致。
    ([UUM-150233](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-150233))

- `Windows`: 修复了当 UI 自动化客户端（如 Narrator）连接时，若在退出过程中收到第二个关闭请求，Windows 播放器会崩溃的问题。
    ([UUM-159257](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159257))

- `Windows`: 修复了在启用“智能应用控制”的 Windows 系统上，编辑器无法启动的问题，原因是 FreeImage.dll 和纹理压缩库未附带数字签名。
    ([UUM-163633](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163633))

- `Windows`: 修复了在窗口化播放器中，输入法候选窗口会覆盖正在编辑的文本的问题。
    ([UUM-146439](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-146439))

- `Windows`: 修复了 Windows 编辑器随附的源代码生成器 DLL 未进行数字签名的问题，该问题导致 Smart App Control 在脚本编译期间将其拦截。
    ([UUM-163628](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163628))

- `XR`: 修复了当前“质量”设置使用渲染管线资源，但默认“图形”设置中未设置任何资源时，单次渲染实例化模式下 UI 工具包面板在右眼视图中渲染异常的问题。
    ([UUM-160570](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160570))




## 6000.3.31f1 版本中的包变更

## 已更新的包

- `com.unity.collab-proxy`: 从 [2.14.0](https://docs.unity3d.com/Packages/com.unity.collab-proxy@2.14//changelog/CHANGELOG.html) 更新至 [2.15.0](https://docs.unity3d.com/Packages/com.unity.collab-proxy@2.15//changelog/CHANGELOG.html)

- `com.unity.inputsystem`: 从 [1.20.1](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20//changelog/CHANGELOG.html) 更新至 [1.20.2](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20//changelog/CHANGELOG.html)

- `com.unity.remote-config`: 从 [4.2.5](https://docs.unity3d.com/Packages/com.unity.remote-config@4.2//changelog/CHANGELOG.html) 更新至 [4.3.0](https://docs.unity3d.com/Packages/com.unity.remote-config@4.3//changelog/CHANGELOG.html)

- `com.unity.services.authentication`: 从 [3.9.0](https://docs.unity3d.com/Packages/com.unity.services.authentication@3.9//changelog/CHANGELOG.html) 更新至 [3.9.1](https://docs.unity3d.com/Packages/com.unity.services.authentication@3.9//changelog/CHANGELOG.html)

- `com.unity.services.core`: 从 [1.19.0](https://docs.unity3d.com/Packages/com.unity.services.core@1.19//changelog/CHANGELOG.html) 更新至 [1.19.1](https://docs.unity3d.com/Packages/com.unity.services.core@1.19//changelog/CHANGELOG.html)

- `com.unity.services.friends`: 从 [1.4.1](https://docs.unity3d.com/Packages/com.unity.services.friends@1.4//changelog/CHANGELOG.html) 更新至 [1.4.2](https://docs.unity3d.com/Packages/com.unity.services.friends@1.4//changelog/CHANGELOG.html)

- `com.unity.services.leaderboards`: [2.3.5](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.3//changelog/CHANGELOG.html) 更新至 [2.4.1](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.4//changelog/CHANGELOG.html)

- `com.unity.services.vivox`: 从 [16.11.0](https://docs.unity3d.com/Packages/com.unity.services.vivox@16.11//changelog/CHANGELOG.html) 更新至 [16.13.0](https://docs.unity3d.com/Packages/com.unity.services.vivox@16.13//changelog/CHANGELOG.html)

- `com.unity.terrain-tools`: 从 [5.3.3](https://docs.unity3d.com/Packages/com.unity.terrain-tools@5.3//changelog/CHANGELOG.html) 更新至 [5.3.4](https://docs.unity3d.com/Packages/com.unity.terrain-tools@5.3//changelog/CHANGELOG.html)

- `com.unity.services.deployment`: 从 [1.8.0](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.8//changelog/CHANGELOG.html) 更新至 [1.8.1](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.8//changelog/CHANGELOG.html)

- `com.unity.services.tooling`: 从 [1.4.1](https://docs.unity3d.com/Packages/com.unity.services.tooling@1.4//changelog/CHANGELOG.html) 更新为 [1.5.1](https://docs.unity3d.com/Packages/com.unity.services.tooling@1.5//changelog/CHANGELOG.html)

- `com.unity.addressables.android`: 从 [1.1.1](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html) 更新至 [1.1.2](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html)

- `com.unity.microsoft.gdk.discovery`: 从 [1.3.0](https://docs.unity3d.com/Packages/com.unity.microsoft.gdk.discovery@1.3//changelog/CHANGELOG.html) 更新至 [1.4.0](https://docs.unity3d.com/Packages/com.unity.microsoft.gdk.discovery@1.4//changelog/CHANGELOG.html)

- `com.unity.steamworks-api`: 从 [1.0.0](https://docs.unity3d.com/Packages/com.unity.steamworks-api@1.0//changelog/CHANGELOG.html) 更新至 [1.1.0](https://docs.unity3d.com/Packages/com.unity.steamworks-api@1.1//changelog/CHANGELOG.html)

**新增软件包**

- [com.unity.pipeline@1.0.1](https://docs.unity3d.com/Packages/com.unity.pipeline@1.0//changelog/CHANGELOG.html)

- [com.unity.pipeline.samples@1.0.1](https://docs.unity3d.com/Packages/com.unity.pipeline.samples@1.0//changelog/CHANGELOG.html)