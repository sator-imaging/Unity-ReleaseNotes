# Unity 6000.3.30f1 LTS
发布于 2026年12月3日 星期四 10:36:13 GMT  
https://unity.com/releases/editor/whats-new/6000.3.30f1

# 6000.3.30f1 中的已知问题

- `辅助功能`: [Android][GameActivity] 当应用在启动时包含辅助功能模块，且被移至后台时，会出现“应用无响应”（ANR）问题
    ([UUM-162994](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162994))

- `Mecanim 动画`: 在替换预览的 FBX 文件并更改其导入设置后，于“动画”窗口中切换片段时，在“MemoryManager::Reallocate”处发生崩溃
    ([UUM-164074](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164074))

- `多人游戏第一人称/第三人称模板`: 在采用多人游戏第一人称射击模板的项目中进入“播放”模式时，执行 memcpy 操作会导致崩溃
    ([UUM-151778](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-151778))

- `搜索`: 域重新加载后调用 SearchService.Request 时，搜索数据库会发生内存泄漏
    ([UUM-161715](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161715))

- `SRP Foundation`: 物理旋转设备时，Logcat 和控制台会记录与 RenderPass 相关的 Android 错误
    ([UUM-157974](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-157974))

- `WebRequest`: 在 Android 设备上恢复网络连接后，UnityWebRequest 会持续约 20~30 秒出现“无法解析目标主机”的错误
    ([UUM-163141](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163141))



# 6000.3.30f1 发布说明

## 改进

- `Editor`: WinEditor：对受管 Bee 程序集进行签名。
    (UUM-162390)



## 修复

- `Android`: 修复了在 Adreno GPU 上使用 OpenGL ES 时，因读取着色器统一变量块绑定时发生越界写入而导致的间歇性崩溃问题。
    (UUM-147815)

- `Android`: 修复了在运行 Android 17 的大屏幕设备（如展开状态的可折叠设备）上，播放器被限制在近似正方形的窗口中而非自动旋转的问题。
    ([UUM-152861](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-152861))

- `Android`: 修复了当“在后台运行”和“预测性返回支持”均启用时，从后台返回后使用“返回”手势或按钮会导致应用关闭的问题。
    ([UUM-159613](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159613))

- `动画`: 修复了在播放中或已采样时，向旧版动画组件添加或移除片段后，销毁由该组件动画化的对象时发生的崩溃问题。
    ([UUM-161463](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161463))

- `资源管道`: 修复了在域重新加载后，当原生导入器替换了某个资源的 ScriptedImporter 时发生的崩溃问题。
    ([UUM-107764](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-107764))

- `Bug Reporter`: 从 .NET 8.0.404 升级至 .NET 10.0.14。

- `Build Pipeline`: 修复了在比较两个默认 ObjectIdentifier 值时抛出的 NullReferenceException 异常。
    ([UUM-161110](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161110))

- `构建系统`: 避免在本地路径字符串中尝试使用 `https://` 时导致 `BuildProgram` 挂起。
    ([UUM-131187](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-131187))

- `DX12`: 修复了在批处理模式下将摄像机渲染到屏幕时发生的崩溃问题。
    (UUM-159254)

- `DX12`: 修复了SRP Batcher使用的常量缓冲区可能在GPU仍在使用时被释放的问题，这会在启用D3D12调试层时导致崩溃。
    (UUM-159253)

- `DX12`: 修复了当在多个检查器窗口中打开的 D3D12 设备滤镜资源被其中一个窗口编辑时，检查器中出现的 ArgumentOutOfRangeException 错误以及滤镜列表格式错误的问题。
    ([UUM-153941](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153941))

- `编辑器`: 修复了当从后台线程（例如在“项目审核器”分析期间）调用 `ObjectNames.NicifyVariableName` 时，出现的“FormatVariableName 只能在主线程中调用”异常。
    (UUM-161327)

- `编辑器`: 修复了“播放器”设置中的 `禁用深度和模板` 选项影响编辑器界面的问题。
    ([UUM-133635](https://issuetracker.unity3d.com/issues/scene-tooling-becomes-whited-out-when-depth-and-stencil-is-disabled-and-color-space-is-set-to-gamma))

- `编辑器`: 修复了在控制台打开包含 `UnityEngine` 作为参数的方法的异常时，选中行不正确的问题。
    ([UUM-136222](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-136222))

- `编辑器`: 修复了在批处理模式下使用 -openfile 参数启动编辑器时，编辑器会崩溃而非显示错误并退出的问题。
    ([UUM-160183](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160183))

- `Editor`: 修复了“CrashReporter::GetInsightsSignedUrlAsync 仅应从主线程调用”的错误，以及由此导致的“Curl 错误 3：URL 被拒绝”的垃圾提示——该提示可能在笔记本电脑休眠、空闲或切换播放模式后出现。
    ([UUM-143628](https://issuetracker.unity3d.com/issues/crashreporter-getinsightssignedurlasync-and-curl-error-3-url-rejected-errors-are-randomly-thrown-in-the-project))

- `编辑器`: \[Linux 编辑器\] 修复了在没有 init 进程的 Docker 容器中，以批处理模式运行的 CI 步骤在编辑器退出后永远无法完成的问题。
    ([UUM-161363](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161363))

- `引擎诊断`: 修复了在 Android 平台上，当引擎诊断崩溃报告上传失败时发生的崩溃问题。
    (UUM-162109)

- `图形`: 避免在使用 GPU 批量蒙皮模式时，将蒙皮网格缓冲区上传至 GPU 失败导致崩溃。现在上传失败会显示明确的错误信息，且在发生失败的每一帧中，蒙皮网格可能会渲染不正确。
    (UUM-141190)

- `图形`: 修复了在 Direct3D 12 渲染器中预热 GraphicsStateCollection 时出现的罕见内存损坏问题。
    (UUM-153131)

- `图形`: 修复了在 Android 系统上使用 sp9863a.so 和 mt6765.so 驱动程序时，从存储加载 Vulkan PSO 导致的崩溃问题。
    ([UUM-125676](https://issuetracker.unity3d.com/issues/vulkan-android-the-player-crashes-on-devices-with-sp9863a-chipset))

- `图形`: 修复了批处理模式构建覆盖材质中自定义渲染队列设置的问题。
    ([UUM-147947](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-147947))

- `Graphics`: 修复了在创建 `RenderTexture` 时，若 `RenderTextureFormat` 值超出范围，`GraphicsCaps:IsFormatSupported` 会引发崩溃的问题。
    ([UUM-158897](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158897))

- `Graphics`: 修复了当 Graphics State Collection 中的资源所引用的着色器发生变化时，这些资源无法重新导入的问题。

- `Graphics`: 修复了 Vulkan 临时内存的“释放后使用”问题。
    ([UUM-151539](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-151539))

- `IL2CPP`: 修复了 Windows x64 平台上因垃圾回收器释放仅由挂起线程的 XMM 寄存器引用的对象而导致的崩溃问题。
    ([UUM-153024](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153024))

- `Linux`: 修复了项目加载完成后，编辑器启动界面仍会留在编辑器窗口后方的问题。
    ([UUM-162098](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162098))

- `macOS`: 修复了在模态对话框打开时，后台编辑器窗口闪烁的问题。
    (UUM-160349)

- `Mono`: 修复了 Windows x64 平台上因垃圾回收器释放仅被挂起线程的 XMM 寄存器引用的对象而导致的崩溃问题。
    ([UUM-153024](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153024))

- `Mono`: 修复了当编辑器中已捆绑了较低版本的同名插件时，无法加载该插件的原生版本的问题。
    ([UUM-150437](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-150437))

- `包管理器`: 修复了不可发现的包错误地显示在 Unity 注册表页面中的问题。
    (UUM-159783)

- `包管理器`: 修复了包管理器窗口中 Unity 生命周期弃用信息显示不正确的问题。
    (UUM-155435)

- `粒子系统`: 在粒子预热过程中不再忽略自定义数据。
    ([UUM-160600](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160600))

- `物理`: 修复了物理调试器窗口“信息”选项卡中“求解器速度迭代”标签被截断的问题。
    ([UUM-161716](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161716))

- `性能分析器`: 修复了在加载场景、重新加载域以及启用分析器时，分析器截图像素缓冲区出现的内存泄漏问题。

- `分析器`: 修复了当玩家窗口被最小化或屏幕尺寸为零时，分析器截图捕获出现的错误。

- `Profiler`: 修复了在 Profiler 记录期间，Burst 编译导致编辑器内存过度增长的问题。
    ([UUM-146460](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-146460))

- `Profiler`: 修复了加载捕获数据后，Profiler 采样有时会显示其他采样名称的问题。

- `Profiler`: 修复了禁用截图功能后，Profiler 截图仍保留已分配内存的问题。

- `场景/游戏视图`: 修复了当场景视图渲染的辅助工具数量超过最大辅助工具顶点数时发生的崩溃问题，例如在大型场景中可视化遮挡剔除时。
    ([UUM-153365](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153365))

- `脚本`: 修复了在 Mac 独立版 IL2CPP 播放器中，当项目包含 Burst 但编译功能被禁用时，导出 Xcode 项目的问题。
    (UUM-160186)

- `脚本`: 修复了因未考虑基于文件的命名空间而导致的序列化问题。
    ([UUM-142256](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-142256))

- `着色器`: 修复了在记录 `CommandBuffer.SetKeyword` 或 `CommandBuffer.DispatchCompute` 等命令后，若计算着色器或光线追踪着色器被销毁，执行该命令缓冲区时发生的崩溃问题。
    ([UUM-161535](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161535))

- `着色器`: 修复了在调用 `Shader.SetGlobalVectorArray` 时，若传入的属性 ID 先前曾用于其他属性类型，会导致断言失败的问题。
    ([UUM-161397](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161397))

- `着色器`: 修复了在 Metal 环境下，当着色器通道为仅片段的关键字（例如带有关键字的 `#pragma target 5.0`）提高目标值，且启用了 GPU 驻留绘制器时，编辑器会崩溃的问题。
    (UUM-156494)

- `着色器`: 修复了场景加载期间因阴影投射器着色器变体在渲染前被编译而导致的帧时间突增问题。
    ([UUM-139592](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-139592))

- `SRP Core`: 修复了构建项目时，控制台中出现来自 `Hidden/Core/DebugOccluder` 的着色器警告的问题。
    ([UUM-159421](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159421))

- `SRP Core`: 修复了当摄像机的“体积触发器”与摄像机本身属于不同的 GameObject 时，渲染调试器中的“体积”面板无法显示体积数据的问题。
    ([UUM-160872](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160872))

- `TextMeshPro`: 修复了 TMP 移动版 SDF 着色器中一个调试符号指令导致的 Addressables 捆绑哈希值不确定性问题。
    ([UUM-153225](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153225))

- `UI Toolkit`: 修复了当 Translate UXML 属性的 X 和 Y 分量相等时，其 Z 分量会丢失的问题。
    ([UUM-159483](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159483))

- `UI Toolkit`: 修复了在触摸设备上，当 `reorderMode` 设置为 `Animated` 时，使用多指重新排序会导致 ListView 项目卡在屏幕上的问题。
    ([UUM-117689](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-117689))

- `UI Toolkit`: 修复了当后续的“&lt;style&gt;”元素覆盖了同一类时，SVG 导入会使用较早“&lt;style&gt;”元素中填充样式的问题。
    ([UUM-161453](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161453))

- `VFX Graph`: 新增了一个问题，即在编辑器运行时销毁对象期间，GPU 可能会崩溃。
    (UUM-159682)

- `视频`: 修复了打开多个网络摄像头会话时可能导致的崩溃问题。
    (UUM-155060)

- `WebGL`: 修复了在 WebGPU 中，当源纹理格式与目标格式不同时，异步 GPU 回读出现的问题。
    (UUM-161129)

- `Windows`: 修复了在使用韩语输入法输入文本并按住键时，Windows 播放器中的鼠标和键盘输入延迟逐渐加剧的问题。
    ([UUM-160091](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160091))

- `XR`: 当头显进入休眠状态或打开系统菜单后，应用程序重新获得焦点时，XR 应用视图可能会锁定在追踪原点并停滞在原地。
    ([UUM-139700](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-139700))




## 6000.3.30f1 版本中的包变更

## 已更新的包

- `com.unity.formats.alembic`: [2.4.7](https://docs.unity3d.com/Packages/com.unity.formats.alembic@2.4//changelog/CHANGELOG.html) 更新至 [2.5.0](https://docs.unity3d.com/Packages/com.unity.formats.alembic@2.5//changelog/CHANGELOG.html)

- `com.unity.mobile.android-logcat`: 从 [1.4.7](https://docs.unity3d.com/Packages/com.unity.mobile.android-logcat@1.4//changelog/CHANGELOG.html) 更新至 [1.5.0](https://docs.unity3d.com/Packages/com.unity.mobile.android-logcat@1.5//changelog/CHANGELOG.html)

- `com.unity.performance.profile-analyzer`: 从 [1.4.2](https://docs.unity3d.com/Packages/com.unity.performance.profile-analyzer@1.4//changelog/CHANGELOG.html) 升级至 [1.5.0](https://docs.unity3d.com/Packages/com.unity.performance.profile-analyzer@1.5//changelog/CHANGELOG.html)

- `com.unity.recorder`: 从 [5.1.7](https://docs.unity3d.com/Packages/com.unity.recorder@5.1//changelog/CHANGELOG.html) 更新至 [5.1.8](https://docs.unity3d.com/Packages/com.unity.recorder@5.1//changelog/CHANGELOG.html)

- `com.unity.services.authentication`: 从 [3.8.1](https://docs.unity3d.com/Packages/com.unity.services.authentication@3.8//changelog/CHANGELOG.html) 更新至 [3.9.0](https://docs.unity3d.com/Packages/com.unity.services.authentication@3.9//changelog/CHANGELOG.html)

- `com.unity.services.core`: [1.18.0](https://docs.unity3d.com/Packages/com.unity.services.core@1.18//changelog/CHANGELOG.html) 更新至 [1.19.0](https://docs.unity3d.com/Packages/com.unity.services.core@1.19//changelog/CHANGELOG.html)

- `com.unity.services.friends`: [1.4.0](https://docs.unity3d.com/Packages/com.unity.services.friends@1.4//changelog/CHANGELOG.html) 更新为 [1.4.1](https://docs.unity3d.com/Packages/com.unity.services.friends@1.4//changelog/CHANGELOG.html)

- `com.unity.services.leaderboards`: 从 [2.3.4](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.3//changelog/CHANGELOG.html) 更新至 [2.3.5](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.3//changelog/CHANGELOG.html)

- `com.unity.services.wire`: 从 [1.6.2](https://docs.unity3d.com/Packages/com.unity.services.wire@1.6//changelog/CHANGELOG.html) 升级至 [1.7.0](https://docs.unity3d.com/Packages/com.unity.services.wire@1.7//changelog/CHANGELOG.html)

- `com.unity.settings-manager`: 从 [2.1.1](https://docs.unity3d.com/Packages/com.unity.settings-manager@2.1//changelog/CHANGELOG.html) 更新至 [2.1.2](https://docs.unity3d.com/Packages/com.unity.settings-manager@2.1//changelog/CHANGELOG.html)

- `com.unity.formats.fbx`: 从 [5.1.6](https://docs.unity3d.com/Packages/com.unity.formats.fbx@5.1//changelog/CHANGELOG.html) 更新至 [5.1.7](https://docs.unity3d.com/Packages/com.unity.formats.fbx@5.1//changelog/CHANGELOG.html)

- `com.autodesk.fbx`: 从 5.1.3 更新至 5.1.5

- `com.unity.transport`: 从 [2.7.4](https://docs.unity3d.com/Packages/com.unity.transport@2.7//changelog/CHANGELOG.html) 更新至 [2.7.5](https://docs.unity3d.com/Packages/com.unity.transport@2.7//changelog/CHANGELOG.html)

- `com.unity.memoryprofiler`: 从 [1.2.0](https://docs.unity3d.com/Packages/com.unity.memoryprofiler@1.2//changelog/CHANGELOG.html) 更新至 [1.2.1](https://docs.unity3d.com/Packages/com.unity.memoryprofiler@1.2//changelog/CHANGELOG.html)

- `com.unity.ai.navigation`: 从 [2.0.16](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0//changelog/CHANGELOG.html) 更新至 [2.0.17](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0//changelog/CHANGELOG.html)

- `com.unity.services.deployment`: 从 [1.7.2](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.7//changelog/CHANGELOG.html) 更新至 [1.8.0](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.8//changelog/CHANGELOG.html)

- `com.unity.dt.app-ui`: 从 [2.3.1](https://docs.unity3d.com/Packages/com.unity.dt.app-ui@2.3//changelog/CHANGELOG.html) 更新至 [2.3.3](https://docs.unity3d.com/Packages/com.unity.dt.app-ui@2.3//changelog/CHANGELOG.html)

- `com.unity.addressables.android`: 从 [1.1.0](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html) 更新至 [1.1.1](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html)

- `com.unity.polyspatial`: 从 [3.3.1](https://docs.unity3d.com/Packages/com.unity.polyspatial@3.3//changelog/CHANGELOG.html) 更新至 [3.4.1](https://docs.unity3d.com/Packages/com.unity.polyspatial@3.4//changelog/CHANGELOG.html)

- `com.unity.polyspatial.visionos`: 从 [3.3.1](https://docs.unity3d.com/Packages/com.unity.polyspatial.visionos@3.3//changelog/CHANGELOG.html) 升级至 [3.4.1](https://docs.unity3d.com/Packages/com.unity.polyspatial.visionos@3.4//changelog/CHANGELOG.html)

- `com.unity.polyspatial.xr`: 从 [3.3.1](https://docs.unity3d.com/Packages/com.unity.polyspatial.xr@3.3//changelog/CHANGELOG.html) 更新至 [3.4.1](https://docs.unity3d.com/Packages/com.unity.polyspatial.xr@3.4//changelog/CHANGELOG.html)

- `com.unity.polyspatial.extensions`: 从 [3.3.1](https://docs.unity3d.com/Packages/com.unity.polyspatial.extensions@3.3//changelog/CHANGELOG.html) 升级至 [3.4.1](https://docs.unity3d.com/Packages/com.unity.polyspatial.extensions@3.4//changelog/CHANGELOG.html)

- `com.unity.xr.visionos`: 从 [3.3.1](https://docs.unity3d.com/Packages/com.unity.xr.visionos@3.3//changelog/CHANGELOG.html) 更新至 [3.4.1](https://docs.unity3d.com/Packages/com.unity.xr.visionos@3.4//changelog/CHANGELOG.html)

- `com.unity.ext.flatsharp`: 从 [2.0.1](https://docs.unity3d.com/Packages/com.unity.ext.flatsharp@2.0//changelog/CHANGELOG.html) 更新至 [2.0.3](https://docs.unity3d.com/Packages/com.unity.ext.flatsharp@2.0//changelog/CHANGELOG.html)

- `com.unity.web.stripping-tool`: 从 [1.4.0](https://docs.unity3d.com/Packages/com.unity.web.stripping-tool@1.4//changelog/CHANGELOG.html) 更新至 [1.4.1](https://docs.unity3d.com/Packages/com.unity.web.stripping-tool@1.4//changelog/CHANGELOG.html)

- `com.unity.cloud.gltfast`: 从 [6.14.1](https://docs.unity3d.com/Packages/com.unity.cloud.gltfast@6.14//changelog/CHANGELOG.html) 更新至 [6.21.0](https://docs.unity3d.com/Packages/com.unity.cloud.gltfast@6.21//changelog/CHANGELOG.html)

**新增软件包**

- [com.unity.external-dependency-manager@2.2.0](https://docs.unity3d.com/Packages/com.unity.external-dependency-manager@2.2//changelog/CHANGELOG.html)