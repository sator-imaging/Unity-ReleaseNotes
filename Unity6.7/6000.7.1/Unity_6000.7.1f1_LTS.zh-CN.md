# Unity 6000.7.1f1 LTS
发布于 2026年12月17日 星期四 13:32:51 GMT  
https://unity.com/releases/editor/whats-new/6000.7.1f1

# 已知问题（ 6000.7.1f1 中的已知问题

- `Burst（主干）`: 在 MPPM 虚拟播放器中进入播放模式时，Burst 编译会被强制禁用
    ([UUM-163863](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163863))

- `缓存服务器`: Accelerator V2 限制：目前，Accelerator V2 的使用仅限于通过 Hub 启动项目的用户。这不包括以 -batchmode 模式启动编辑器，或直接启动 Unity 编辑器可执行文件的用户 \(UUM-165903\)

- `内容构建`: 在启用“优化网格数据”时，Addressables 构建中会被移除材质所需的网格顶点数据
    ([UUM-167223](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-167223))

- `内容目录`: 当进入“播放模式”时，若加载的内容目录其根资产引用了 URP 全局设置，编辑器会关闭且不生成崩溃报告
    ([UUM-166252](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-166252))

- `CoreCLR`: 使用 ModelImporter 保存动画片段时，其自定义曲线会丢失。clipAnimations
    ([UUM-164737](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164737))

- `Metal`: [macOS] 编辑器窗口最大化并恢复时发生内存泄漏
    ([UUM-164727](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164727))

- `Mono`: 当 API 兼容性级别设置为 .NET Framework 时，出现 CS0433 “ApplicationSettingsBase 同时存在于” 的编译错误
    ([UUM-167274](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-167274))

- `uGUI Framework`: 为 6000.3 编写的自定义 ILayoutElement 和 LayoutGroup 脚本在升级至 6000.6 或更高版本后无法编译
    ([UUM-168088](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-168088))



# 6000.7.1f1 发布说明

## 功能

- `2D`: 在着色器图中添加了“采样光照纹理”节点，该节点可在屏幕位置采样 2D 光照纹理，包括单通道实例化 XR，适用于“精灵自定义光照”和“精灵无光照”图。

- `编辑器`: 添加了 `-skipSceneTemplateDialog` 命令行参数，可在首次打开项目时跳过场景模板对话框。

- `iOS`: 新增了“最小窗口宽度”和“最小窗口高度”播放器设置，用于设定 iPad 应用在窗口化多任务模式下可缩放到的最小窗口尺寸。

- `Package Manager`: 新增对 `sampleFor` 清单属性的支持，允许包将其自身声明为所列包的示例。

- `包管理器`: 现在可从“包管理器”窗口安装 Asset Store 中已弃用的 UPM 包版本。

- `包管理器`: 处于封闭网络环境的用户将能够导出未签名的 UPM 包。



## 改进

- `2D`: 改进了“自定义物理轮廓”模块中的“轮廓细节”滑块，使其对在精灵的“每单位像素”设置下不再产生额外效果的范围进行阴影处理，并使其对齐到该范围的起始位置；此外，未保存细节的精灵现在起始值不会高于该数值。

- `文本`: 优化了“高级文本生成器”的性能，包括仅更改文本颜色时，以及 UI 工具包在作业工作线程上生成文本时的表现。
    (UUM-163579)

- `UI 工具包`: 当 USS 过滤器引用非过滤器定义的资源时，现在会记录一条警告。



## 变更

- `包管理器`: 当编辑器的云环境设置为生产环境或预发布环境以外的值时，包管理器现将使用生产环境。



## 修复

- `2D`: 对 Light2D 自定义材质的更改现可直接应用于使用该材质的灯光，无需重新加载域或进入“播放”模式。
    ([UUM-152882](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-152882))

- `2D`: 将 2D 光源的“光源类型”从“提供者”更改后，`Light2DProvider.GetMesh` 返回的网格将不再发生改变或被清空。
    ([UUM-163191](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163191))

- `2D`: 修复了当 `SpriteRenderer.sprite` 被更改为不包含次级纹理的精灵时，精灵仍保留前一个精灵法线贴图的情况
    ([UUM-161252](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161252))

- `2D`: 修复了当场景未出现在“构建配置文件”场景列表中且“移除未使用的 2D 变体”选项开启时，使用 `BuildPipeline.BuildPlayer` 构建的玩家模型中，当场景未出现在“构建配置文件”场景列表中且“移除未使用的 2D 变体”选项开启时，2D 光照阴影缺失的问题。
    ([UUM-160655](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160655))

- `2D`: 修复了在包含具有无效碰撞体类型的瓦片的地砖地图上执行“重做”操作时发生的崩溃问题。
    ([UUM-162880](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162880))

- `2D`: 修复了“自定义物理轮廓”模块中，当“轮廓细节”设置较高时，生成的轮廓顶点数量较少且与精灵边缘存在较大间隙的问题。
    ([UUM-165082](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-165082))

- `2D`: 修复了当 HDR 模拟比例大于 1 时，使用 Light2D 着色器图材质的自由形态和精灵灯光在 Alpha 混合重叠操作下渲染过暗的问题。
    ([UUM-161407](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161407))

- `2D`: 修复了 GridLayout.GetBoundsLocal、LocalToCell、LocalToCellInterpolated 和 WorldToCell 在参数为 NaN 或无穷大时触发断言日志的问题； 现在会抛出 ArgumentException 异常。
    ([UUM-165146](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-165146))

- `2D`: 修复了在单通道实例化 XR 模式下，精灵遮罩和 2D 光源仅渲染单只眼睛的问题，该问题会导致被遮罩的精灵消失，或未被遮罩且受光的精灵在另一只眼睛中显示出位置错误的光照。
    (UUM-164015)

- `2D`: 修复了当网格单元大小或贴图锚点发生变化时，采用“网格”碰撞体类型的贴图对应的 2D 碰撞体形状未更新的问题。
    ([UUM-164715](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164715))

- `无障碍功能`: 修复了使用 GameActivity 入口点和无障碍模块的 Android 应用在启动期间被移至后台时可能停止响应（ANR）的问题。
    ([UUM-162994](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162994))

- `Android`: 修复了应用使用 FLAG_ACTIVITY_CLEAR_TASK 重新启动时 Activity 崩溃的问题
    ([UUM-162658](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162658))

- `Android`: 修复了启用了“在后台运行”功能且不可调整大小的应用，在某些设备上从睡眠状态唤醒并以纵向模式解锁后，仍保持横向显示尺寸的问题。
    (UUM-155088)

- `Android`: 修复了在使用 OpenGLES 时，尝试向已弃用的辅助显示屏输出画面会导致三星 Exynos 设备崩溃的问题。
    ([UUM-163428](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163428))

- `动画`: 修复了在调用 `AnimationUtility.ConstrainToPolynomialCurve` 时传入 `null` 的 `AnimationCurve` 所导致的崩溃问题。现在会抛出 `ArgumentNullException` 异常。
    ([UUM-164861](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164861))

- `Animation`: 修复了当 PlayableGraph 中使用的模型动画片段被重新导入后又被删除时，编辑器会崩溃的问题。
    ([UUM-164354](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164354))

- `动画`: 修复了当使用类型非 UnityEngine.Object 的 EditorCurveBinding 调用 AnimationUtility.GetEditorCurveValueType、GetFloatValue、GetObjectReferenceValue 或 GetDiscreteIntValue 时，编辑器会崩溃的问题。
    ([UUM-164058](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164058))

- `动画`: 修复了一个问题：当 AssetBundles 包含 AnimatorController 时，在未修改的资源不同构建版本之间，其内容和 CRC 值可能会因之前的编辑器操作而不同。
    ([UUM-162601](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162601))

- `动画`: 修复了整数和对象引用属性，确保当“覆盖”层的权重为 0.5 或更小时，这些属性会保留来自下层层的值，而不是重置为 。
    ([UUM-161002](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161002))

- `资源导入`: 修复了在启用“生成光照贴图 UV”功能导入模型时，若因“智能应用控制”等原因导致 UV 展开器无法启动，编辑器会崩溃的问题。
    ([UUM-164046](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164046))

- `资源管道`: 修复了在资源导入过程中，于“打开文件失败”对话框中选择“取消”时发生的崩溃问题。
    ([UUM-160151](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160151))

- `资源管道`: 修复了在重新序列化包含预制件的多个资源时，AssetDatabase.ForceReserializeAssets 运行速度极慢的问题。
    (UUM-125054)

- `资源管道`: 修正了 AssetDatabase.SaveAssetIfDirty 的文档描述，该文档此前错误地指出 AssetModificationProcessor.OnWillSaveAssets 不会被调用。
    ([UUM-162863](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162863))

- `构建管道`: 修复了在玩家构建中，实例化对象的 Loadable 引用始终为 null 的问题。
    (UUM-161162)

- `构建管道`: 修复了当“构建分析”窗口较窄时，“资源”选项卡检查器及其“选择”按钮被截断的问题。
    ([UUM-155301](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-155301))

- `Burst`: 修复了 Burst 在确定性模式下对 ILogB 的编译错误
    (UUM-164461)

- `Burst`: 修复了标量比较内置函数 `cmpgt`、 `cmpge`、`cmpngt` 和 `cmpnge`（`_ss` 和 `_sd` 变体）在 `Sse` 和 `Sse2` 中于托管执行时返回错误的上界元素的问题。
    ([UUM-161682](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161682))

- `Burst`: 修复了变量移位内联函数 `Avx2.sllv_epi64`、`srlv_epi64` 和 `srav_epi32`（包括 256 位变体）在托管执行中，当移位计数大于元素宽度或其高位被设置时，返回错误结果的问题。
    ([UUM-161684](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161684))

- `Burst`: 修复了在托管执行中，当输入为 NaN 或有符号零时，`Sse` 和 `Sse2` 中的 `min` 和 `max` 内置函数返回的结果与硬件指令不一致的问题。
    ([UUM-161687](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161687))

- `Burst`: 修复了 `Sse4_2` 显式长度字符串比较内置函数（`cmpestrm`、`cmpestri` 及 `cmpestr*` 标志变体）在受管执行中，当请求取反且长度为负数或大于向量长度，或者输入包含有效零元素时，返回错误结果的问题。
    ([UUM-161686](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161686))

- `Burst`: 修复了在托管执行中，`Avx.mm256_permute2f128_ps`、`mm256_permute2f128_pd`、 `mm256_permute2f128_si256` 以及 `Avx2.mm256_permute2x128_si256` 在托管执行中忽略了控制值的清零位，导致在硬件指令返回零的情况下，这些函数却返回了非零通道。
    ([UUM-161685](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161685))

- `Burst`: 修复了在托管执行中，当输入为 NaN、无穷大或采用“舍入到最接近的偶数”规则时，`F16C.cvtph_ps` 和 `F16C.cvtps_ph` 返回错误结果的问题。
    ([UUM-161681](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161681))

- `Burst`: 修复了在托管执行中，当字节移位计数为 16 或更大时，`Ssse3.alignr_epi8` 和 `Avx2.mm256_alignr_epi8` 在托管执行中发生越界读取的问题。
    ([UUM-161683](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161683))

- `编辑器`: 修复了在 `EditorApplication.playModeStateChanged` 回调抛出异常后，脚本在“播放模式”下重新编译时记录的“DefaultScenario 状态不匹配”断言错误。
    ([UUM-164137](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164137))

- `Editor`: 修复了在调用 EndStaticPreview\(\) 之前清理 PreviewRenderUtility 时导致编辑器崩溃的问题。
    ([UUM-158966](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158966))

- `编辑器`: 修复了在“层级”窗口中使用“创建空父对象”创建的 GameObject 无法进入重命名模式的问题。
    ([UUM-163850](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163850))

- `编辑器`: 修复了在 Mac 上快速复制音频文件时出现的错误。
    ([UUM-147840](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-147840))

- `编辑器`: 修复了在搜索过滤器激活时选择项目导致“层次结构”窗口内容偏移一帧的问题。
    ([UUM-163845](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163845))

- `编辑器`: 修复了当启用 MSBuild 编译管道且 csc.rsp 文件中包含 -warnaserror+ 选项时，项目审核器将编译器警告误报为错误的问题。
    (UUM-163174)

- `编辑器`: 项目审核器：报告源自 VisualEffectAssets 的网格读写问题。
    ([UUM-161609](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161609))

- `编辑器`: Windows：修复了在“播放模式”下，输入法候选项窗口偏离文本光标的问题，尤其是在使用自定义 UI 缩放时。
    ([UUM-162381](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162381))

- `引擎诊断`: 修复了在启用了“诊断数据收集”功能的 iOS 构建配置文件处于活动状态时，tvOS 和 visionOS Xcode 项目通过脚本构建时，其隐私清单中声明诊断数据类型的issues。
    (UUM-163761)

- `Entities`: 减少了 LocalToWorldSystem 中使用的栈空间，以避免在深层层次结构中发生栈溢出
    (UUM-164217)

- `Entities Graphics`: 修复了 D3D11 中的 Entities Graphics 因在 映射 SparseUploader 中的 LockBufferForWrite 图形缓冲区时，导致停滞而引发的 GPU 帧时间过长问题。
    (UUM-160399)

- `GI`: 修复了在 Lightmapping.SetLightDirty 调用中使用 null 光源时，编辑器崩溃的问题。
    ([UUM-163803](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163803))

- `Graphics`: 添加了 boot.config 设置 `vulkan-pso-max-size-mb`，用于控制持久化管道状态缓存的大小限制（0 = 无限制； Android 平台默认值为 50 MB，其他平台为无限制\)。现在，当驱动程序的管道缓存超过限制时，日志会报告缓存大小、限制值以及需要更改的设置，而不是仅显示“无法获取管道缓存数据”。
    ([UUM-159420](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159420))

- `Graphics`: 确保 GPU 皮肤处理的中间缓冲区位于 GPU 内存中，以提升独立 GPU 的性能。
    ([UUM-132599](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-132599))

- `图形`: 修复了 HDRP ReflectionProbeTextureCache 泄漏临时渲染纹理的问题。例如，每次将立方体探针上传至图集后，若处于空闲状态 60 帧，就会泄漏两个渲染纹理对象 \(E.g. 关卡加载，以及游戏过程中图集的更新）。
    ([UUM-164338](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164338))

- `Graphics`: 修复了 HDRP 的 LocalVolumetricFog 从未通过在 OnDestroy 中释放纹理材质来销毁其纹理材质的问题
    ([UUM-164550](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164550))

- `Graphics`: 修复了在默认构造的 ScriptableRenderContext 上调用 ScriptableRenderContext.Cull 时发生的崩溃。现在编辑器会抛出 InvalidOperationException 异常。
    ([UUM-163651](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163651))

- `Graphics`: 修复了在 Unity Graphics Kernel 设备上使用图形任务进行渲染时，临时缓冲区中发生的断言失败问题。
    (UUM-162213)

- `Graphics`: 修复了在渲染调试器中启用 Mipmap Streaming 调试视图会导致材质被修改的问题，该问题会在保存项目时触发关于不可变包资源被修改的警告。
    ([UUM-161534](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161534))

- `图形`: 修复了 `AttachmentDescriptor` 构造函数忽略 `target`、`loadExistingContents`、`storeResults` 和 `resolve` 参数的问题。这是因为默认构造函数的实现缺失。现有代码可能已正确初始化了加载/存储参数。
    ([UUM-163434](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163434))

- `Graphics`: 修复了在 Camera::StandaloneRenderToCubemap 方法调用时，因 EditorCameraUtils.RenderToCubemap 方法被调用时，传入的 Camera 为 null 所导致的崩溃。
    ([UUM-164738](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164738))

- `Graphics`: 修复了当使用 List 并配合 LOD 级别大于 0 的 Mesh 调用 Mesh.GetIndices 时，该方法返回错误索引的问题。
    (UUM-162480)

- `Graphics`: 修复了在启用 Vulkan 预变换时，设备旋转导致 URP 出现渲染异常的问题。渲染图不再合并附件不匹配的渲染通道。
    ([UUM-157173](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-157173))

- `Graphics`: 修复了在没有管道屏障的情况下，Vulkan 原生插件无法保持通过 Mipmap 流式传输的纹理处于活动状态的问题。请在调用 AccessTextureByID 时配合使用 kUnityVulkanResourceAccess_MarkOnly。
    (UUM-157492)

- `IMGUI`: 修复了在调用 EditorGUIUtility.GetBuiltinSkin 时，若 EditorSkin 值无效会导致编辑器崩溃的问题，现在该情况会抛出 ArgumentOutOfRangeException 异常。
    ([UUM-164864](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164864))

- `输入系统`: 修复了在动作启用后立即通过动作回调禁用该动作时，可能引发的 `NullReferenceException` 以及动作未通过初始状态检查的问题。
    (UUM-111690)

- `输入系统`: 修复了当自定义处理器、 交互或复合参数应用于 ushort 或 uint 字段时引发的 ArgumentException。
    ([UUM-163006](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163006))

- `输入系统`: 修复了一个问题：InputTestFixture 的清理操作会导致项目范围内的操作处于未分配且禁用状态，因此当场景在测试 fixture 设置完成前启用了这些操作时，后续运行的测试将无法从测试设备接收输入。
    ([UUM-144337](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-144337))

- `输入系统`: 修复了当 AxisComposite 的 minValue 和 maxValue 未以 0 为中心时，其返回的幅度不正确的问题（例如，在完全驱动时返回 0.5 或无穷大）。
    ([UUM-162991](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162991))

- `输入系统`: 修复了 InputAction.RemoveAllBindingOverrides 无法从通过 ID 引用该动作的绑定中移除覆盖设置的问题，例如使用 InputActionMap.AddBinding\(path, action\) 添加的绑定。
    ([UUM-163426](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163426))

- `输入系统`: 修复了 NormalizeProcessor，使其在零值不在 min 和 max 中点时，将零值映射为 0。
    ([UUM-163385](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163385))

- `输入系统`: 修复了在 macOS 上有线 Xbox 手柄的扳机值在单次按下期间会从 1 循环回 0 数次的问题。
    ([UUM-131559](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-131559))

- `输入系统`: 修复了在使用输入系统时，当另一根手指在触摸屏上移动期间点击 UI 工具包按钮，该按钮无响应的问题。
    ([UUM-138638](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-138638))

- `输入系统`: 修复了在 macOS 上的设备模拟器中，输入大写字母后，UI Toolkit 指针事件会错误报告 Shift 键被按下的问题。
    ([UUM-156797](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-156797))

- `iOS`: 修复了 iOS Xcode 项目中的隐私清单在启用“诊断数据收集”时未声明所收集数据类型的问题。
    (UUM-159168)

- `内核`: 对 FixedString、UnsafeText 和 NativeText 调用 TrimEnd\(\) 和 Trim\(\) 时，若移除错误字符会导致编辑器崩溃。
    ([UUM-163119](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163119))

- `macOS`: 编辑器：修复了当 macOS 编辑器使用 -logFile 选项将日志输出到控制台时，崩溃堆栈跟踪无法显示的问题。
    (UUM-163704)

- `多人游戏`: 修复了多人游戏模式窗口中的弃用通知将 Unity 7.1 列为移除版本，而非 Unity 的未来版本的问题。
    (UUM-166144)

- `包管理器`: 修复了在查询注册表中不存在的包版本（例如未发布的版本）后，包查询功能会在 30 秒内无法返回任何版本的问题。

- `物理引擎`: 修复了当 `Physics.ContactModifyEvent` 忽略碰撞中部分（而非全部）接触点时，在“单向”或“双向”摩擦条件下发生的崩溃问题。
    ([UUM-161320](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161320))

- `Physics 2D`: 修复了“ChainGeometry”以及“PhysicsComposer.CreateChainGeometry”返回的链在顶点被释放后仍被读取已释放内存的问题；启用内存回收检查后，现在会抛出异常。
    (UUM-166129)

- `Physics 2D`: 修复了“PhysicsDestructor.SliceResult”、“PhysicsDestructor.FragmentResult”、“PhysicsQuery.WorldMoverResult” 以及回调目标结果在经过“Dispose”处理或被释放两次后，仍会读取已释放内存的问题；启用垃圾回收检查后，这些情况现在会抛出“ObjectDisposedException”。
    ([UUM-164844](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164844))

- `Physics 2D`: 修复了在调用“Physics2D.CircleCast”时，若半径为 NaN 导致的断言错误； 当 2D 物理查询接收到 NaN 参数，或除距离以外的无限大参数时，现在会记录一条警告并返回空结果。
    ([UUM-161335](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161335))

- `Physics 2D`: 修复了当复选框被切换，或点击“全部禁用”或“全部启用”时，图层碰撞矩阵未记录“撤销”操作的问题。
    ([UUM-164391](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164391))

- `Profiler`: 修复了当单个采样具有超过 65535 个子项时，任务分析器在相应帧中无法显示所有标记的问题。
    (UUM-164032)

- `Profiler`: 修复了 RawFrameDataView.GetSampleMetadataAsString 和 HierarchyFrameDataView.GetItemMetadata 返回的分析器采样元数据字符串中，非 ASCII 字符显示混乱的问题。
    ([UUM-164110](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164110))

- `Profiler`: 修复了向 `ProfilerRecorder.StartNew` 传递空统计名称时引发的 `NullReferenceException` 异常。
    ([UUM-164112](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164112))

- `Profiler`: 修复了“Profiler 捕获”列表中已打开的捕获高亮区域比悬停高亮区域更窄的问题。
    ([UUM-133337](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-133337))

- `Profiler`: 修复了在进入“播放”模式时开始的捕获中，Profiler 截图时间轴有时会为第一帧显示两个缩略图的问题。
    ([UUM-152559](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-152559))

- `场景管理器`: 修复了使用 LoadSceneMode.Single 加载内容目录场景时，由于未卸载未使用的资源，导致每次场景切换都会造成内存增长的问题。
    (UUM-161067)

- `场景/游戏视图`: 修复了在 Windows 系统上使用韩文输入法（Hangul 模式）时，若文本字段仍在编辑中，右键单击场景视图后首次按键会被忽略的问题。此修复同时解决了在“运行”模式下，运行时 IMGUI 文本字段中输入的首个字符无法显示的问题。
    (UUM-147371)

- `脚本编写`: 修复了当在命名空间上方和内部均声明了 using 别名时，生成的 AutoStaticsCleanup 代码中出现的编译错误 \(CS1537\)。
    ([UUM-164131](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164131))

- `脚本`: 修复了 `SerializableManagedRef::AssertKlassMeetsRequirements` 中一个误报的断言，该问题会导致当某个 `MonoBehaviour` 持有 `[SerializeReference]` 字段，且该字段的具体类型直接携带 `[ExtensionOfNativeClass]` 属性（而非从父类继承而来）时，进入“播放模式”会导致崩溃。
    (UUM-148726)

- `脚本`: 修复了当 Awaitable 正在完成时，其 CancellationToken 被另一个线程取消可能导致的程序冻结问题。
    ([UUM-165325](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-165325))

- `脚本`: 修复了在 ExecutionContext.SuppressFlow 代码块内调用带有可取消 CancellationToken 的 Awaitable 方法时抛出 InvalidOperationException 的问题。
    ([UUM-162760](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162760))

- `脚本`: 修复了代码覆盖率报告中，在工作线程上的作业中运行的代码未被计入覆盖率的问题。
    ([UUM-151173](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-151173))

- `脚本`: 修复了在非开发版播放器中，当“堆栈跟踪”类型设置为“仅脚本”时，日志错误中的堆栈跟踪为空的问题。
    ([UUM-162758](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162758))

- `脚本`: 修复了在某些场景下，当程序集包含由 ApiUpdater 更新的类型引用时，程序集损坏的问题
    ([UUM-164419](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164419))

- `序列化`: 修复了当对某个对象调用 `EditorJsonUtility.FromJsonOverwrite` 时，若该对象的 `SerializeReference` 数据类型从结构体（struct）变为类（class）或反之，会导致编辑器崩溃的问题。

- `Shadergraph`: 修复了由 HLSL 函数创建的节点上的某个输入，当该输入是成分少于四个的动态向量、float1 或 int1 时，会忽略其默认值的问题。
    ([UUM-162814](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162814))

- `Shadergraph`: 修复了一个问题，即当使用以逗号作为小数分隔符的区域格式（如德语或法语）时，由 HLSL 函数创建的节点上的 Range 和 Default 值会被错误读取。
    ([UUM-162813](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162813))

- `Shadergraph`: 修复了当从 HLSL 函数创建的节点中，若相关提示未以 sg: 前缀开头，其 Static 和 Referable 提示会被拒绝的问题。
    ([UUM-162812](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162812))

- `Shadergraph`: 修复了在 UI Toolkit Shader Graph 中，进入“播放”模式后节点预览不再渲染的问题。
    ([UUM-163950](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163950))

- `着色器`: 控制台日志消息中新增了关于导致崩溃/超时的着色器变体已启用关键字的详细信息。编辑器日志文件（editor.log）中也已添加了扩展详情。

- `着色器`: 修复了使用内置标准着色器时，来自“着色器变体收集”中提取的着色器变体在使用内置的标准着色器时，会被错误地从构建中移除。
    ([UUM-146254](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-146254))

- `SRP Core`: 修复了在 macOS 上创建或打开 URP 项目时记录的“使用了可能未初始化的变量”着色器警告。
    ([UUM-157663](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-157663))

- `SRP Core`: 修复了在缩小 NativeArray 时，ArrayExtensions.ResizeArray 会抛出 ArgumentException 的问题。
    ([UUM-159070](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159070))

- `SRP Core`: 修复了 CoreMatrixUtils.MultiplyProjectionMatrix 和 MultiplyOrthoMatrix 在处理正交矩阵时返回错误的底行，以及当 centered 为 false 时 MultiplyOrthoMatrix 仍使用居中代码路径的问题。
    ([UUM-163462](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163462))

- `SRP Core`: 修复了当分配的范围完全超出最大值或低于最小值时，FloatRangeParameter 和 NoInterpFloatRangeParameter 会存储超出其最小值和最大值的数值（起始值大于结束值）的问题。
    ([UUM-158894](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158894))

- `SRP Core`: 修复了当 TextureCurve 的两个边界均不为 0 时，在边界附近进行循环求值会导致结果不正确的问题。
    ([UUM-158632](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158632))

- `SRP Core`: 修复了 ObservableList.ItemAdded 方法在添加列表中已存在的项目时，报告了先前相同项目的索引，而非新项目的索引。
    ([UUM-163095](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163095))

- `SRP Core`: 修复了当渲染调试器面板和小部件数量超过 16 个时，顺序相同的面板和小部件会以随机顺序显示的问题。
    ([UUM-163096](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163096))

- `SRP Core`: 修复了在单面几何体（例如用作屋顶的平面）下，前几十帧中表面缓存的间接光照出现暗淡且斑驳的问题。
    (UUM-163517)

- `SRP Core`: 修复了在调用 AddKey 或 RemoveKey 后，TextureCurve.length 仍返回先前键数的问题。
    ([UUM-162859](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162859))

- `SRP Core`: 修复了当切换已分配纹理的纹理参数的覆盖状态时，VolumeComponent.GetStateHash 值未发生变化的问题。
    ([UUM-162811](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162811))

- `Text`: 修复了在使用“高级文本生成器”时，包含制表符的文本行会向下移动并变高的问题。
    ([UUM-162298](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162298))

- `Text`: 修复了“高级文本生成器”在 `nobr` 富文本标签内将单词拆分为两半的问题，现在该标签会像 CSS `white-space: nowrap 一样，保持文本在一行上。
    ([UUM-162975](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162975))

- `文本`: 修复了“高级文本生成器”在 mspace 标签的 duospace 属性无值时忽略该属性的问题。
    ([UUM-158349](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158349))

- `TextMeshPro`: 修复了在调用 TMP_Text.SetText 时，若传入格式字符串和两个整数参数，会引发编译器错误 \(CS0121\) 的问题。
    ([UUM-158930](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158930))

- `TextMeshPro`: 修复了删除多行内容后，多行输入字段的滚动条仍停留在文本末尾之外的问题。
    ([UUM-107498](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-107498))

- `TextMeshPro`: 修复了保存由内置或包内字体生成的 TextMeshPro 字体资源时出现的错误。
    ([UUM-149516](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-149516))

- `TextMeshPro`: 修复了 `<font>` 标签渲染时，其材质名称与同一文本中较早出现的标签中的材质名称不一致的问题。
    ([UUM-158406](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158406))

- `TextMeshPro`: 修复了当组件的“字体大小”增加时，位于“大小”标签内或具有指定大小的文本样式中的加粗文本会出现字母间距变宽的问题。
    ([UUM-136998](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-136998))

- `TextMeshPro`: 修复了使用“高级文本生成器”生成的文本会忽略脚本对字体资源的“间距偏移”和“制表符倍数”所做的更改的问题。
    ([UUM-162121](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162121))

- `TextMeshPro`: 修复了在检查器中从“TextMesh Pro”的右键菜单选择“重置”后，其界面文本会变得非常小的issues。
    ([UUM-130515](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-130515))

- `TextMeshPro`: 修复了在 Mono 环境下运行时，对于某些宽度 \(WD%\) 值（例如 8），TextMeshPro 的“自动调整大小”功能无法正确设定字体大小的的问题。
    ([UUM-131645](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-131645))

- `Timeline`: 修复了静音轨道上的静音按钮工具提示显示为“Umute”而非“Unmute”的问题。
    ([UUM-164142](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164142))

- `时间轴`: 修复了当添加新片段或修改现有片段的开始时间时，起始时间相同的片段顺序可能会被调换的问题。
    ([UUM-145582](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-145582))

- `uGUI`: 修复了当启用“强制展开子元素”或子元素具有灵活尺寸时，水平和垂直布局组会将子元素拉伸至超出其布局元素最大宽度或最大高度的问题。
    ([UUM-147839](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-147839))

- `UI Toolkit`: 修复了在域重新加载后，从 UI 视口或层级视图中无法粘贴已剪切的 UI 文档元素的问题。
    ([UUM-164363](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164363))

- `UI 工具包`: 修复了在编辑具有独立属性抽屉的绑定（例如 LocalizedString 绑定）时，会引发 NullReferenceException 的问题。
    (UUM-160734)

- `UI Toolkit`: 修复了 UI Toolkit 元素在切换到另一个动画片段后，仍会在播放器中保留先前 UI 动画片段的动画值的问题。
    ([UUM-158090](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158090))

- `UI Toolkit`: 修复了当带有滤镜的旋转元素的子元素沿 Z 轴平移时，世界空间面板会随之移动和调整大小的错误。
    ([UUM-163600](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163600))

- `UI Toolkit`: 修复了在 `justify-content: space且没有其他子元素时，绝对定位元素会出现无效位置的问题。
    ([UUM-162866](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162866))

- `UI Toolkit`: 修复了未设置偏移量的绝对定位元素在居中或对齐到末端时，会忽略父元素的内边距和边框以及自身外边距的问题。

- `UI Toolkit`: 修复了当 USS 规则将 `transition-property` 设置为非属性名称的值（例如 长度值。
    ([UUM-163443](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163443))

- `UI Toolkit`: 修复了当 USS 网格轨道使用带有单个参数的 minmax\(\) 时，样式更新中出现的 ArgumentOutOfRangeException 异常。现在，导入器会针对此值发出警告。
    ([UUM-163438](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163438))

- `UI 工具包`: 修复了在 GenericDropdownMenu 打开时销毁面板会抛出异常的问题。
    (UUM-165123)

- `UI 工具包`: 修复了通过名称（未指定文件 ID）引用滤镜着色器图的 USS 过滤器无法应用的问题。
    (UUM-163545)

- `UI Toolkit`: 修复了在 ListView、 TreeView、MultiColumnListView 或 MultiColumnTreeView 中无法显示目标项，且行高取决于行内容。
    ([UUM-162969](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162969))

- `UI Toolkit`: 修复了组件的`[RegisterCallback]` 处理程序或其 `[StyleProperty]` 同步操作抛出的 `InvalidOperationException`，该问题发生在同一事件的先前回调已移除该组件时。
    (UUM-162717)

- `UI Toolkit`: 修复了阿拉伯语 Lam-Alef 连字在 UXML 检查器预览和 UI 构建器画布中无法渲染的问题。
    ([UUM-164006](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164006))

- `UI Toolkit`: 修复了 AssetTableEntry 在再次添加到表格时仍保留旧数据缓存的问题。
    ([UUM-162826](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162826))

- `UI 工具包`: 修复了当线性渐变仅更改角度单位（例如从 90deg 变为 0.25turn）时，背景图像过渡效果仍会触发的现象。
    ([UUM-163673](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163673))

- `UI 工具包`: 修复了通过 `RegisterCallback` 注册带参数值的回调函数，在 `EventArg.Unregister` 从同一元素中移除等值参数后，该回调会被跳过的问题。

- `UI Toolkit`: 修复了当 `[VisualElementComponent]` 结构体同时声明了 `[OnComponentChanged]` 方法和 `[UxmlObjectReference]` 字段时出现的编译错误。
    (UUM-163936)

- `UI Toolkit`: 修复了在使用 UI Test Framework 包的项目中，RuntimeUITestFixture 引发的 CS0618 过时 API 警告。
    (UUM-163958)

- `UI Toolkit`: 修复了主题导入的样式表在未重新导入前，对面板样式更改无效的问题。
    (UUM-160336)

- `UI Toolkit`: 修复了当 EventCallbackGroup.Unregister 移除错误的回调时，而该回调本身也已单独注册，或者另一个已注册的组以相同的回调开头。

- `UI Toolkit`: 修复了当值仅更改单位时（ 例如从 90deg 变为 0.25turn 时，滤镜和背景滤镜的过渡效果便会启动。
    ([UUM-163622](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163622))

- `UI Toolkit`: 修复了在 USS 中创建的带单位的滤镜值与通过脚本创建且数值相同的 FilterParameter 之间，FilterParameter 相等性检查返回 false 的问题。
    ([UUM-163621](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163621))

- `UI 工具包`: 修复了带有 `flex-wrap` 属性的弹性容器无法对仅因 `column-gap` 或 `row-gap` 而溢出的项目进行换行包装的问题。
    ([UUM-162869](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162869))

- `UI 工具包`: 修复了当容器具有不均匀的横向内边距或边框，或者其子元素具有不均匀的横向外边距时，`flex-wrap: wrap-reverse` 会将行放置在错误一侧的问题。
    ([UUM-162867](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162867))

- `UI 工具包`: 修复了每次渲染 SVG 缩略图时图形内存都会增加的问题，这在为数千个 SVG 文件生成缩略图时可能会耗尽内存。
    (UUM-162582)

- `UI 工具包`: 修复了在 `grid-column` 和 `grid-row` 值中使用 `auto` 或以 `span` 开头（例如 `span 2` / `span 4`）时出现的导入警告。
    ([UUM-163903](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163903))

- `UI Toolkit`: 修复了当对同一元素调用两次 `RegisterCallback` 时，若传入的对象相同但参数类型不同，会引发 `InvalidCastException` 的问题。
    ([UUM-165347](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-165347))

- `UI 工具包`: 修复了非正方形元素上的线性渐变背景以扭曲角度渲染的问题。
    ([UUM-160804](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160804))

- `UI Toolkit`: 修复了在 Xcode 27 中本地化包导致 iOS 项目无法运行的问题。2 时，将“Tests”目标的 InfoPlist.strings 组添加到主组中，从而解决了该问题。
    (UUM-164807)

- `UI Toolkit`: 修复了在使用 Swift Xcode 项目类型的 iOS 项目导出时，本地化包抛出异常的问题。
    (UUM-164828)

- `UI Toolkit`: 修复了移除并重新添加工具栏后，新创建的 TSS 主题文件未出现在 UI Builder 主题下拉列表中的问题。
    ([UUM-164023](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164023))

- `UI Toolkit`: 修复了在曲面世界空间元素上使用指针选取时，光线落在元素边缘或边缘附近时返回结果不一致的问题。
    (UUM-163561)

- `UI 工具包`: 修复了当边框厚度大于其边框半径时，元素背景的单个像素会从边框角落透出的问题。
    ([UUM-159554](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159554))

- `UI 工具包`: 修复了样式表重新导入后，“样式表”窗口中样式表标题显示为“&lt;null&gt;”的问题。
    (UUM-160335)

- `UI Toolkit`: 修复了当面板设置缩放比例为 2 时，使用 MeshGenerationContext.DrawText 绘制的文本大小仅为 Label 的一半的问题。
    ([UUM-164240](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164240))

- `UI Toolkit`: 修复了使用“高级文本生成器”的文本字段在失去焦点或被重绘后，有时会显示过时的光标位置、选中状态或文本的问题。
    ([UUM-162431](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162431))

- `UI 工具包`: 修复了使用“高级文本生成器”时，宽度为分数值的文本有时渲染的行数与其布局框不一致的问题。
    (UUM-162742)

- `UI 工具包`: 修复了 UI 构建器检查器中的角度单位下拉菜单中列出了“无”和“初始”选项，但选中后无任何效果的问题。
    ([UUM-159103](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159103))

- `UI 工具包`: 修复了将项目拖动到列表末尾时，ListView 的拖动悬停条会被交替行背景遮挡的问题。
    ([UUM-163103](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163103))

- `UI 工具包`: 修复了当数据源类型包含大量路径时，UI 构建器中的“数据源路径”字段会遗漏嵌套路径的问题。
    ([UUM-163810](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163810))

- `UI 工具包`: 修复了在轨道数量设置为 0 后，UI 构建器中的“模板列”和“模板行”列表仍显示 1fr 轨道的问题。
    ([UUM-162948](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162948))

- `UI 工具包`: 修复了重新导入文本所用字体文件后，UI 工具包中的文本消失并出现“无法生成文本”错误的问题。
    ([UUM-162073](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162073))

- `UI Toolkit`: 修复了在选中场景 UI 文档的文档行时，UI 视口粘贴功能不可用的问题。
    ([UUM-164360](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164360))

- `UI 工具包`: 修复了 UXML 导入错误和警告在控制台中未包含源资源路径的问题。
    ([UUM-165227](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-165227))

- `UI 工具包`: 使“UI 工具包示例”窗口的 Z-Index 页面能够适应较窄的窗口宽度，并修复了“动画 Z-Index”示例的堆叠顺序。
    (UUM-165124)

- `Unity Physics`: 修复了当物体对具有多个接触流形时（例如复合碰撞体在两处接触），直接求解物体出现失去接触、跳跃或穿透碰撞体，以及模拟结果无法重复的问题。
    (UUM-162201)

- `URP`: 修复了渲染管线转换器，使其在转换预制体实例子对象上的后处理体积时不再停止响应；此前该问题会导致“项目审核器”中的“迁移至 URP”修复按钮卡在“正在运行转换器”状态。
    ([UUM-163940](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163940))

- `URP`: 修复了渲染调试器中“覆盖绘制模式”设置的语法错误提示。
    ([UUM-164455](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164455))

- `VFX Graph`: 修复了“资源” > “创建” > “视觉效果” > “视觉效果默认设置”会无提示地覆盖现有“视觉效果默认设置”资源的问题。现在，新资源将以唯一名称创建在所选文件夹中。
    ([UUM-163412](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163412))

- `VFX Graph`: 修复了黑板属性的编辑操作有时可以撤销但无法重做的问题。
    ([UUM-162215](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162215))

- `视频`: 对于在 Windows 系统上带有容器裁剪的 H.264 或 H.265 片段，VideoClip.width 和 VideoClip.height 现在在 Windows 系统上，对于带有容器裁剪的 H.264 或 H.265 片段，会报告完整的编码尺寸。此行为现已与 OSX 保持一致。
    ([UUM-150233](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-150233))

- `Windows`: 修复了在启用 Smart App Control 的 Windows 系统上编辑器无法启动的问题，原因是 FreeImage.dll 和纹理压缩库未附带数字签名。
    ([UUM-163633](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163633))




## 6000.7.1f1 版本中的包变更

## 已更新的包

- `com.unity.ide.rider`: [3.0.38](https://docs.unity3d.com/Packages/com.unity.ide.rider@3.0//changelog/CHANGELOG.html) 更新至 [3.1.2](https://docs.unity3d.com/Packages/com.unity.ide.rider@3.1//changelog/CHANGELOG.html)

- `com.unity.services.authentication`: 从 [3.9.0](https://docs.unity3d.com/Packages/com.unity.services.authentication@3.9//changelog/CHANGELOG.html) 更新至 [3.9.1](https://docs.unity3d.com/Packages/com.unity.services.authentication@3.9//changelog/CHANGELOG.html)

- `com.unity.services.leaderboards`: 从 [2.3.5](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.3//changelog/CHANGELOG.html) 更新至 [2.4.1](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.4//changelog/CHANGELOG.html)

- `com.unity.services.wire`: [1.7.0](https://docs.unity3d.com/Packages/com.unity.services.wire@1.7//changelog/CHANGELOG.html) 更新至 [1.7.1](https://docs.unity3d.com/Packages/com.unity.services.wire@1.7//changelog/CHANGELOG.html)

- `com.unity.services.deployment`: 从 [1.8.0](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.8//changelog/CHANGELOG.html) 升级至 [1.8.1](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.8//changelog/CHANGELOG.html)

- `com.unity.services.tooling`: [1.4.1](https://docs.unity3d.com/Packages/com.unity.services.tooling@1.4//changelog/CHANGELOG.html) 更新为 [1.5.1](https://docs.unity3d.com/Packages/com.unity.services.tooling@1.5//changelog/CHANGELOG.html)

- `com.unity.addressables.android`: 从 [1.1.1](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html) 升级至 [1.1.2](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html)

- `com.unity.services.levelplay`: 从 [9.5.0](https://docs.unity3d.com/Packages/com.unity.services.levelplay@9.5//changelog/CHANGELOG.html) 更新至 [9.7.0](https://docs.unity3d.com/Packages/com.unity.services.levelplay@9.7//changelog/CHANGELOG.html)

- `com.unity.services.multiplayer`: 从 [2.4.1](https://docs.unity3d.com/Packages/com.unity.services.multiplayer@2.4//changelog/CHANGELOG.html) 更新至 [2.5.1](https://docs.unity3d.com/Packages/com.unity.services.multiplayer@2.5//changelog/CHANGELOG.html)

**新增软件包**

- [com.unity.ui.figma@1.0.0](https://docs.unity3d.com/Packages/com.unity.ui.figma@1.0//changelog/CHANGELOG.html)