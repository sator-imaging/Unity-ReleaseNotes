# Unity 6000.0.87f1 LTS
发布于 2026年12月10日 星期四 09:21:47 GMT  
https://unity.com/releases/editor/whats-new/6000.0.87f1

# 6000.0.87f1 中的已知问题

- `着色器系统`: 使用 SceneManager.LoadSceneAsync 反复切换场景时，播放器会永久停止响应
    ([UUM-156125](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-156125))



# 6000.0.87f1 发布说明

## 改进

- `编辑器`: WinEditor：对受管理的 Bee 程序集进行签名。
    (UUM-162390)

- `Mono`: 当运行时统计信息被禁用时，通过跳过 JIT 阶段计时来降低 JIT 编译开销。
    (UUM-158476)



## 变更

- `Text`: 将 FreeType 更新至 2.15.0 版本，该版本在 macOS 上增加了对镜像 Apple Color Emoji 字形的支持，并略微调整了“Hinted Smooth”和“OS Default”字体渲染模式下文本的渲染方式。

- `XR`: 对于仍存在的设备，`UnityEngine.XR.InputDevices.deviceDisconnected` 和 `UnityEngine.XR.InputDevices.deviceConnected` 以及旧版 `XRNode` 的跟踪丢失通知，在应用程序暂停/恢复时将不再触发。 `InputDevice` 句柄现在在暂停/恢复期间仍保持有效，而不会失效。如果您曾使用这些回调在恢复时重新获取句柄或重新应用设备状态，请改用 `OnApplicationPause` 或 `Application.focusChanged`。



## 修复

- `Android`: Bouncy Castle 升级（从 1.70 到 1.86）。由密钥库管理器 (Keystore Manager) 创建的新签名密钥使用 4096 位 RSA 算法和 SHA256withRSA 证书，而非 2048位 RSA 和 SHA1withRSA。现有密钥保持不变。
    (UUM-156925)

- `Android`: 修复了在同时启用“后台运行”和“预测性返回支持”时，从后台返回后“返回”手势/按钮会关闭应用的问题。
    ([UUM-159613](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159613))

- `Android`: 将 OpenJDK 从 17.0.18+8 更新至 17.0.21+9，以修复受影响的 eMudhra 中间证书问题。
    ([UUM-158390](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158390))

- `资源管道`: 修复了在导入资源时，若在“打开文件失败”对话框中选择“取消”会导致崩溃的问题。
    ([UUM-160151](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160151))

- `Bug Reporter`: 从 .NET 8.0.404 升级至 .NET 10.0.14。

- `Build Pipeline`: 修复了在比较两个默认 ObjectIdentifier 值时抛出的 NullReferenceException 异常。
    ([UUM-161110](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161110))

- `构建系统`: 避免在本地路径字符串中尝试使用 `https://` 时导致 `BuildProgram` 挂起。
    ([UUM-131187](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-131187))

- `编辑器`: 修复了在后台线程（例如在“项目审核器”分析期间）调用 `ObjectNames.NicifyVariableName` 时触发的“`FormatVariableName` 只能在主线程中调用”异常。
    (UUM-161327)

- `编辑器`: 修复了在 macOS 上退出编辑器时偶尔发生的崩溃问题。
    ([UUM-160348](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160348))

- `编辑器`: 修复了在控制台中打开包含 `UnityEngine` 作为参数的方法的异常时，选中行不正确的问题。
    ([UUM-136222](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-136222))

- `Editor`: 修复了在批处理模式下使用 `-openfile` 参数启动编辑器时，编辑器会崩溃而非显示错误并正常退出的问题。
    ([UUM-160183](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160183))

- `Editor`: 修复了在启用渲染图时，以立方贴图为目标的渲染请求无法渲染任何内容的问题。
    (UUM-147726)

- `编辑器`: 修复了在域重新加载期间，编辑器有时会在 CloudJob 工作线程的 ujob_execute_job 函数中崩溃，随后在下次域重新加载时挂起的问题。分析服务会在域重新加载期间重启，而其队列中的第一个任务可能依赖于重启前的某个任务。
    ([UUM-158326](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158326))

- `Editor`: 修复了“CrashReporter::GetInsightsSignedUrlAsync 仅应从主线程调用”的错误，以及由此导致的“Curl 错误 3：URL 被拒绝”的垃圾提示——该问题可能在笔记本电脑休眠、空闲或切换播放模式后出现。
    ([UUM-143628](https://issuetracker.unity3d.com/issues/crashreporter-getinsightssignedurlasync-and-curl-error-3-url-rejected-errors-are-randomly-thrown-in-the-project))

- `引擎诊断`: ANR 报告现会归因于该进程最后一次无响应的会话。
    (UUM-157717)

- `引擎诊断`: 修复了在 Android 系统上，当引擎诊断崩溃报告上传失败时导致的崩溃问题。
    (UUM-162109)

- `引擎诊断`: 修复了 Android 应用在启动时报告多余会话的问题，该问题会导致首个会话因时间戳无效而终止。
    (UUM-157715)

- `GI`: 修复了在 macOS 上使用 Unity Compute 光照烘焙器时，探针遮挡可能烘焙不正确的问题。
    ([UUM-160178](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160178))

- `图形`: 当使用 GPU 批量骨骼绑定模式将带骨骼绑定的网格缓冲区上传至 GPU 失败时，避免发生崩溃。 现在上传失败时会显示清晰的错误信息，且在发生失败的每一帧中，带骨骼的网格可能会渲染不正确。
    (UUM-141190)

- `Graphics`: 修复了在 Android 系统上使用 sp9863a.so 以及 mt6765.so 驱动程序。
    ([UUM-125676](https://issuetracker.unity3d.com/issues/vulkan-android-the-player-crashes-on-devices-with-sp9863a-chipset))

- `Graphics`: 修复了在编辑器中使用 Direct3D 12 图形 API 加载 RenderDoc 时，控制台会记录断言错误的问题。
    (UUM-115796)

- `图形`: 修复了为骨骼绑定网格使用 GraphicsState.SetMeshData 创建的 GraphicsStateCollection 进行预热时，生成的管道与渲染不匹配的问题，因此该管道在 Vulkan 上的首次渲染时仍会被创建。
    (UUM-156721)

- `Graphics`: 修复了在使用超出范围的 `RenderTextureFormat` 值创建 `RenderTexture` 时，`GraphicsCaps:IsFormatSupported` 方法引发的崩溃问题。
    ([UUM-158897](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158897))

- `Graphics`: 修复了 Vulkan 临时内存的“释放后使用”问题。
    ([UUM-151539](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-151539))

- `IL2CPP`: 修复了垃圾回收器（GC）可能在线程对象退出后仍保留其内存的问题。
    ([UUM-149541](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-149541))

- `Linux`: 修复了在 Linux 系统上，当窗口管理器在项目加载过程中关闭编辑器启动屏幕时导致的崩溃问题。
    ([UUM-132175](https://issuetracker.unity3d.com/issues/linux-crash-on-editorlaunchscreen-platformeditorlaunchscreen-setprogress-when-opening-a-project))

- `Mono`: 修复了当编辑器中已捆绑了较低版本的同名原生插件时，该插件无法被加载的问题。
    ([UUM-150437](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-150437))

- `网络`: 将 libcurl 库更新至 8.23.0。

- `物理`: 修复了物理调试器窗口的“信息”选项卡中“求解器速度迭代”标签被截断的问题。
    ([UUM-161716](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161716))

- `性能分析器`: 修复了在性能分析器记录数据期间，进行突发编译时编辑器内存增长过快的问题。
    ([UUM-146460](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-146460))

- `Profiler`: 修复了与 GraphicsStateCollection 分配相关的未根结点分配的标记问题。
    ([UUM-139555](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-139555))

- `场景/游戏视图`: 修复了当场景视图渲染的控件数量超过最大控件顶点数时发生的崩溃问题，例如在大型场景中可视化遮挡剔除时。
    ([UUM-153365](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153365))

- `脚本`: 修复了在 Mac 独立版 IL2CPP 播放器中，当项目包含 Burst 但编译功能被禁用时导出 Xcode 项目的问题。
    (UUM-160186)

- `安全性`: 修复了因内存分配失败导致 HarfBuzz 中发生空指针解引用，从而在文本整形过程中引发潜在崩溃的问题。
    (UUM-153188)

- `着色器`: 确保材质属性在编辑器中不会被关键字覆盖。
    ([UUM-133561](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-133561))

- `着色器`: 确保材质属性，以防止在编辑器中覆盖关键字。
    ([UUM-76775](https://issuetracker.unity3d.com/issues/material-dot-enablekeyword-method-has-no-effect-on-the-material-when-calling-it-on-the-manually-instanced-material))

- `着色器`: 修复了在调用 `Shader.SetGlobalVectorArray` 时，若传入的属性 ID 此前曾用于其他属性类型，会导致断言失败的问题。
    ([UUM-161397](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161397))

- `Shaders`: 修复了在 Metal 环境下，当着色器通道为仅片段的关键字（例如带关键字的 `#pragma target 5.0`）提升目标值，且启用了 GPU 驻留绘制器时，编辑器会崩溃的问题。
    (UUM-156494)

- `着色器`: 修复了场景加载期间因阴影投射着色器变体在渲染前被编译而导致的帧时间突增问题。
    ([UUM-139592](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-139592))

- `SRP Core`: 修复了构建项目时，`Hidden/Core/DebugOccluder` 引发的着色器警告出现在控制台的问题。
    ([UUM-159421](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159421))

- `Text`: 修复了一个 FreeType 漏洞 \(CVE-2026-23865\)，该漏洞在加载格式错误的变量字体时可能导致越界读取。
    ([UUM-140975](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-140975))

- `文本`: 修复了存储在包中的动态字体资源的问题：当其动态数据被设置为在构建时清空时，这些资源的图集和字形数据仍会保留在播放器构建中。
    ([UUM-153199](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153199))

- `TextCore`: 修复了当 FontAsset.CreateFontAsset 从字体文件路径创建字体资源时，会记录“无法加载字体样式”警告的问题。
    (UUM-163347)

- `TextMeshPro`: 修复了在导入 TMP 基本资源后关闭 TMP 导入器窗口时可能出现的“缺少 TextMesh Pro 基本资源”错误。
    ([UUM-147231](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-147231))

- `uGUI`: 修复了在将 CanvasRenderer 重新父级关联到另一个 Canvas 的帧中，CanvasRenderer.absoluteDepth 和 Graphic.depth 返回 -1，且光线投射无法命中 Graphic 的问题。
    ([UUM-159099](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159099))

- `URP`: 修复了当像素级精确摄像机（Pixel Perfect Camera）覆盖投影设置时，摄像机检查器（Camera Inspector）中显示的消息中的拼写错误。
    ([UUM-161661](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161661))

- `VFX Graph`: 新增了一个问题，即在编辑器运行时销毁对象期间，GPU 可能会崩溃。
    (UUM-159682)

- `Windows`: 修复了 Windows 编辑器随附的源代码生成器 DLL 未进行数字签名的问题，该问题导致 Smart App Control 在脚本编译期间将其拦截。
    ([UUM-163628](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163628))

- `XR`: 当头显进入休眠状态或打开系统菜单后，应用程序重新获得焦点时，XR 应用视图可能会锁定在追踪原点并停滞在原地。
    ([UUM-139700](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-139700))




## 6000.0.87f1 版本中的软件包变更

## 已更新的软件包

- `com.unity.collab-proxy`: [2.14.0](https://docs.unity3d.com/Packages/com.unity.collab-proxy@2.14//changelog/CHANGELOG.html) 更新至 [2.15.0](https://docs.unity3d.com/Packages/com.unity.collab-proxy@2.15//changelog/CHANGELOG.html)

- `com.unity.formats.alembic`: 从 [2.4.7](https://docs.unity3d.com/Packages/com.unity.formats.alembic@2.4//changelog/CHANGELOG.html) 更新至 [2.5.0](https://docs.unity3d.com/Packages/com.unity.formats.alembic@2.5//changelog/CHANGELOG.html)

- `com.unity.mobile.android-logcat`: 从 [1.4.7](https://docs.unity3d.com/Packages/com.unity.mobile.android-logcat@1.4//changelog/CHANGELOG.html) 更新至 [1.5.0](https://docs.unity3d.com/Packages/com.unity.mobile.android-logcat@1.5//changelog/CHANGELOG.html)

- `com.unity.performance.profile-analyzer`: 从 [1.4.2](https://docs.unity3d.com/Packages/com.unity.performance.profile-analyzer@1.4//changelog/CHANGELOG.html) 升级至 [1.5.0](https://docs.unity3d.com/Packages/com.unity.performance.profile-analyzer@1.5//changelog/CHANGELOG.html)

- `com.unity.recorder`: 从 [5.1.7](https://docs.unity3d.com/Packages/com.unity.recorder@5.1//changelog/CHANGELOG.html) 更新至 [5.1.8](https://docs.unity3d.com/Packages/com.unity.recorder@5.1//changelog/CHANGELOG.html)

- `com.unity.remote-config`: 从 [4.2.5](https://docs.unity3d.com/Packages/com.unity.remote-config@4.2//changelog/CHANGELOG.html) 升级至 [4.3.0](https://docs.unity3d.com/Packages/com.unity.remote-config@4.3//changelog/CHANGELOG.html)

- `com.unity.services.core`: 从 [1.18.0](https://docs.unity3d.com/Packages/com.unity.services.core@1.18//changelog/CHANGELOG.html) 更新至 [1.19.1](https://docs.unity3d.com/Packages/com.unity.services.core@1.19//changelog/CHANGELOG.html)

- `com.unity.services.friends`: 从 [1.3.0](https://docs.unity3d.com/Packages/com.unity.services.friends@1.3//changelog/CHANGELOG.html) 更新至 [1.4.1](https://docs.unity3d.com/Packages/com.unity.services.friends@1.4//changelog/CHANGELOG.html)

- `com.unity.services.leaderboards`: 从 [2.3.3](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.3//changelog/CHANGELOG.html) 更新至 [2.3.5](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.3//changelog/CHANGELOG.html)

- `com.unity.services.vivox`: [16.10.0](https://docs.unity3d.com/Packages/com.unity.services.vivox@16.10//changelog/CHANGELOG.html) 至 [16.13.0](https://docs.unity3d.com/Packages/com.unity.services.vivox@16.13//changelog/CHANGELOG.html)

- `com.unity.services.wire`: [1.6.2](https://docs.unity3d.com/Packages/com.unity.services.wire@1.6//changelog/CHANGELOG.html) 升级至 [1.7.0](https://docs.unity3d.com/Packages/com.unity.services.wire@1.7//changelog/CHANGELOG.html)

- `com.unity.formats.fbx`: 从 [5.1.6](https://docs.unity3d.com/Packages/com.unity.formats.fbx@5.1//changelog/CHANGELOG.html) 更新至 [5.1.7](https://docs.unity3d.com/Packages/com.unity.formats.fbx@5.1//changelog/CHANGELOG.html)

- `com.autodesk.fbx`: 从 5.1.3 升级至 5.1.5

- `com.unity.terrain-tools`: 从 [5.3.3](https://docs.unity3d.com/Packages/com.unity.terrain-tools@5.3//changelog/CHANGELOG.html) 升级至 [5.3.4](https://docs.unity3d.com/Packages/com.unity.terrain-tools@5.3//changelog/CHANGELOG.html)

- `com.unity.transport`: 从 [2.7.4](https://docs.unity3d.com/Packages/com.unity.transport@2.7//changelog/CHANGELOG.html) 升级至 [2.7.5](https://docs.unity3d.com/Packages/com.unity.transport@2.7//changelog/CHANGELOG.html)

- `com.unity.memoryprofiler`: 从 [1.1.12](https://docs.unity3d.com/Packages/com.unity.memoryprofiler@1.1//changelog/CHANGELOG.html) 更新至 [1.2.1](https://docs.unity3d.com/Packages/com.unity.memoryprofiler@1.2//changelog/CHANGELOG.html)

- `com.unity.ai.navigation`: 从 [2.0.16](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0//changelog/CHANGELOG.html) 更新至 [2.0.17](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0//changelog/CHANGELOG.html)

- `com.unity.services.deployment`: 从 [1.7.2](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.7//changelog/CHANGELOG.html) 更新至 [1.8.0](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.8//changelog/CHANGELOG.html)

- `com.unity.addressables.android`: 从 [1.1.0](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html) 更新至 [1.1.1](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html)

- `com.unity.cloud.gltfast`: 从 [6.14.1](https://docs.unity3d.com/Packages/com.unity.cloud.gltfast@6.14//changelog/CHANGELOG.html) 更新至 [6.21.0](https://docs.unity3d.com/Packages/com.unity.cloud.gltfast@6.21//changelog/CHANGELOG.html)

**新增软件包**

- [com.unity.external-dependency-manager@2.2.0](https://docs.unity3d.com/Packages/com.unity.external-dependency-manager@2.2//changelog/CHANGELOG.html)