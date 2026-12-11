# Unity 6000.0.87f1 LTS
Published at Thu, 10 Dec 2026 09:21:47 GMT  
https://unity.com/releases/editor/whats-new/6000.0.87f1

# Known Issues in 6000.0.87f1

- `Shader System`: Player stops responding permanently when scenes are repeatedly switched with SceneManager.LoadSceneAsync
    ([UUM-156125](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-156125))



# 6000.0.87f1 Release Notes

## Improvements

- `Editor`: WinEditor: sign managed Bee assemblies.
    (UUM-162390)

- `Mono`: Reduced JIT compile overhead by skipping JIT phase timing when runtime statistics are disabled.
    (UUM-158476)



## Changes

- `Text`: Updated FreeType to version 2.15.0, which adds support for mirrored Apple Color Emoji glyphs on macOS and slightly changes how text renders in the Hinted Smooth and OS Default font rendering modes.

- `XR`: `UnityEngine.XR.InputDevices.deviceDisconnected` and `UnityEngine.XR.InputDevices.deviceConnected`, and legacy `XRNode` tracking-lost notifications, no longer fire across an application pause/resume for a device that is still present. `InputDevice` handles now stay valid across pause/resume instead of going stale. If you used those callbacks to re-acquire handles or re-apply device state on resume, use `OnApplicationPause` or `Application.focusChanged` instead.



## Fixes

- `Android`: Bouncy Castle upgrade \(from 1.70 to 1.86\). New signing keys created by the Keystore Manager use 4096-bit RSA and a SHA256withRSA certificate, instead of 2048-bit RSA and SHA1withRSA. Existing keys are not changed.
    (UUM-156925)

- `Android`: Fixed problem with Back gesture/button closing the app after returning from background when "Run In Background" and "Predictive Back Support" are both enabled.
    ([UUM-159613](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159613))

- `Android`: Updated OpenJDK from 17.0.18+8 to 17.0.21+9, to fix the compromised eMudhra intermediate certificates.
    ([UUM-158390](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158390))

- `Asset Pipeline`: Fixed a crash when selecting Cancel in the "Opening file failed" dialog while an asset was being imported.
    ([UUM-160151](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160151))

- `Bug Reporter`: Upgraded from .NET 8.0.404 to .NET 10.0.14.

- `Build Pipeline`: Fixed a NullReferenceException thrown when comparing two default ObjectIdentifier values.
    ([UUM-161110](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161110))

- `Build System`: Avoid BuildProgram hang when trying to use https:// in a local path string.
    ([UUM-131187](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-131187))

- `Editor`: Fixed a "FormatVariableName can only be called from the main thread" exception when ObjectNames.NicifyVariableName was called from a background thread, such as during Project Auditor analysis.
    (UUM-161327)

- `Editor`: Fixed an intermittent crash when quitting the Editor on macOS.
    ([UUM-160348](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160348))

- `Editor`: Fixed incorrect line being selected when opening exception from console with a method using UnityEngine as a parameter.
    ([UUM-136222](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-136222))

- `Editor`: Fixed issue where the Editor crashed instead of exiting with an error when launched with -openfile in batch mode.
    ([UUM-160183](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160183))

- `Editor`: Fixed render requests with cubemap destination rendering nothing when render graph is enabled.
    (UUM-147726)

- `Editor`: Fixed the Editor sometimes crashing in ujob_execute_job on the CloudJob worker thread during a domain reload, and then hanging on the next domain reload. Analytics restarts during a domain reload, and its first queued job could depend on a job from before the restart.
    ([UUM-158326](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158326))

- `Editor`: Fixed `CrashReporter::GetInsightsSignedUrlAsync should only be called from the main thread` errors and the resulting `Curl error 3: URL rejected` spam that could appear after laptop sleep, idle, or play mode toggles.
    ([UUM-143628](https://issuetracker.unity3d.com/issues/crashreporter-getinsightssignedurlasync-and-curl-error-3-url-rejected-errors-are-randomly-thrown-in-the-project))

- `Engine Diagnostics`: ANR reports are now attributed to the last session of the process that stopped responding.
    (UUM-157717)

- `Engine Diagnostics`: Fixed a crash on Android when an Engine Diagnostics crash report upload failed.
    (UUM-162109)

- `Engine Diagnostics`: Fixed Android apps reporting an extra session at launch, which ended the first session with an invalid timestamp.
    (UUM-157715)

- `GI`: Fixed probe occlusion that could bake incorrectly on macOS with the Unity Compute light baker.
    ([UUM-160178](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160178))

- `Graphics`: Avoid crashing when uploading skinned mesh buffers to the GPU fails using GPU Batched skinning mode. The upload failure now results in a clear error message and skinned meshes may render incorrectly each frame the failure occurs.
    (UUM-141190)

- `Graphics`: Fixed a Vulkan PSO loading from storage crash on Android with sp9863a.so and mt6765.so drivers.
    ([UUM-125676](https://issuetracker.unity3d.com/issues/vulkan-android-the-player-crashes-on-devices-with-sp9863a-chipset))

- `Graphics`: Fixed an assertion error logged to the Console when loading RenderDoc in the Editor with the Direct3D 12 graphics API.
    (UUM-115796)

- `Graphics`: Fixed an issue where warming up a GraphicsStateCollection created with GraphicsState.SetMeshData for a skinned mesh created a pipeline that didn't match the draw, so the pipeline was still created at first draw on Vulkan.
    (UUM-156721)

- `Graphics`: Fixed crash in `GraphicsCaps:IsFormatSupported` when creating a RenderTexture with an out-of-range RenderTextureFormat value.
    ([UUM-158897](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158897))

- `Graphics`: Fixed use-after-free of Vulkan scratch memory.
    ([UUM-151539](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-151539))

- `IL2CPP`: Fixed issue where memory from a thread object could be kept alive by the GC past its exit.
    ([UUM-149541](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-149541))

- `Linux`: Fixed a crash on Linux when the window manager closed the Editor launch screen during project load.
    ([UUM-132175](https://issuetracker.unity3d.com/issues/linux-crash-on-editorlaunchscreen-platformeditorlaunchscreen-setprogress-when-opening-a-project))

- `Mono`: Fixed an issue where a native plugin version would not be loaded when the same plugin was bundled with the editor at a lower version.
    ([UUM-150437](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-150437))

- `Networking`: Updated libcurl library to 8.23.0.

- `Physics`: Fixed the "Solver Velocity Iterations" label being cut off in the Info tab of the Physics Debugger window.
    ([UUM-161716](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161716))

- `Profiler`: Fixed excessive Editor memory growth during Burst compilation while the Profiler is recording.
    ([UUM-146460](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-146460))

- `Profiler`: Fixed labelling of Unrooted Allocations associated with GraphicsStateCollection Allocations.
    ([UUM-139555](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-139555))

- `Scene/Game View`: Fixed a crash when the Scene view draws more gizmos than the maximum gizmo vertex count, for example while visualizing Occlusion Culling in a large scene.
    ([UUM-153365](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153365))

- `Scripting`: Fixed exporting Xcode project for Mac Standalone IL2CPP Player with Burst in project, but compilation disabled.
    (UUM-160186)

- `Security`: Fixed a potential crash in text shaping caused by a null-pointer dereference in HarfBuzz when memory allocation fails.
    (UUM-153188)

- `Shaders`: Ensured material properties to prevent keyword overrides in the Editor.
    ([UUM-133561](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-133561))

- `Shaders`: Ensured material properties to prevent keyword overrides in the Editor.
    ([UUM-76775](https://issuetracker.unity3d.com/issues/material-dot-enablekeyword-method-has-no-effect-on-the-material-when-calling-it-on-the-manually-instanced-material))

- `Shaders`: Fixed an assertion failure when calling Shader.SetGlobalVectorArray with an invalid property ID that was previously used with a different property type.
    ([UUM-161397](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161397))

- `Shaders`: Fixed an Editor crash on Metal when a shader pass raised its target for a fragment-only keyword \(for example \#pragma target 5.0 with a keyword\) and the GPU Resident Drawer was enabled.
    (UUM-156494)

- `Shaders`: Fixed frame time spikes during scene load caused by shadow caster shader variants being compiled before they were drawn.
    ([UUM-139592](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-139592))

- `SRP Core`: Fixed a shader warning from `Hidden/Core/DebugOccluder` appearing in the Console when building a project.
    ([UUM-159421](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159421))

- `Text`: Fixed a FreeType vulnerability \(CVE-2026-23865\) that could cause an out-of-bounds read when loading a malformed variable font.
    ([UUM-140975](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-140975))

- `Text`: Fixed dynamic font assets stored in packages keeping their atlas and glyph data in the player build when their dynamic data was set to be cleared on build.
    ([UUM-153199](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153199))

- `TextCore`: Fixed an "Unable to load font face" warning that FontAsset.CreateFontAsset logged when it created a font asset from a font file path.
    (UUM-163347)

- `TextMeshPro`: Fixed a "TextMesh Pro Essential Resources are missing" error that could appear when closing the TMP Importer window after importing the TMP Essential Resources.
    ([UUM-147231](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-147231))

- `uGUI`: Fixed CanvasRenderer.absoluteDepth and Graphic.depth returning -1, and raycasts missing the Graphic, on the frame it is reparented to a different Canvas.
    ([UUM-159099](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159099))

- `URP`: Fixed a typo in the Camera Inspector message shown when a Pixel Perfect Camera overrides the projection settings.
    ([UUM-161661](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161661))

- `VFX Graph`: Added an issue where the GPU could crash during editor time object destruction.
    (UUM-159682)

- `Windows`: Fixed the source generator DLLs shipped with the Windows Editor not being digitally signed, which caused Smart App Control to block them during script compilation.
    ([UUM-163628](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163628))

- `XR`: The XR app view could become locked to the tracking origin and frozen in place when the application regained focus after the headset went to sleep or a system menu was opened.
    ([UUM-139700](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-139700))




## Package changes in 6000.0.87f1

## Packages updated

- `com.unity.collab-proxy`: [2.14.0](https://docs.unity3d.com/Packages/com.unity.collab-proxy@2.14//changelog/CHANGELOG.html) to [2.15.0](https://docs.unity3d.com/Packages/com.unity.collab-proxy@2.15//changelog/CHANGELOG.html)

- `com.unity.formats.alembic`: [2.4.7](https://docs.unity3d.com/Packages/com.unity.formats.alembic@2.4//changelog/CHANGELOG.html) to [2.5.0](https://docs.unity3d.com/Packages/com.unity.formats.alembic@2.5//changelog/CHANGELOG.html)

- `com.unity.mobile.android-logcat`: [1.4.7](https://docs.unity3d.com/Packages/com.unity.mobile.android-logcat@1.4//changelog/CHANGELOG.html) to [1.5.0](https://docs.unity3d.com/Packages/com.unity.mobile.android-logcat@1.5//changelog/CHANGELOG.html)

- `com.unity.performance.profile-analyzer`: [1.4.2](https://docs.unity3d.com/Packages/com.unity.performance.profile-analyzer@1.4//changelog/CHANGELOG.html) to [1.5.0](https://docs.unity3d.com/Packages/com.unity.performance.profile-analyzer@1.5//changelog/CHANGELOG.html)

- `com.unity.recorder`: [5.1.7](https://docs.unity3d.com/Packages/com.unity.recorder@5.1//changelog/CHANGELOG.html) to [5.1.8](https://docs.unity3d.com/Packages/com.unity.recorder@5.1//changelog/CHANGELOG.html)

- `com.unity.remote-config`: [4.2.5](https://docs.unity3d.com/Packages/com.unity.remote-config@4.2//changelog/CHANGELOG.html) to [4.3.0](https://docs.unity3d.com/Packages/com.unity.remote-config@4.3//changelog/CHANGELOG.html)

- `com.unity.services.core`: [1.18.0](https://docs.unity3d.com/Packages/com.unity.services.core@1.18//changelog/CHANGELOG.html) to [1.19.1](https://docs.unity3d.com/Packages/com.unity.services.core@1.19//changelog/CHANGELOG.html)

- `com.unity.services.friends`: [1.3.0](https://docs.unity3d.com/Packages/com.unity.services.friends@1.3//changelog/CHANGELOG.html) to [1.4.1](https://docs.unity3d.com/Packages/com.unity.services.friends@1.4//changelog/CHANGELOG.html)

- `com.unity.services.leaderboards`: [2.3.3](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.3//changelog/CHANGELOG.html) to [2.3.5](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.3//changelog/CHANGELOG.html)

- `com.unity.services.vivox`: [16.10.0](https://docs.unity3d.com/Packages/com.unity.services.vivox@16.10//changelog/CHANGELOG.html) to [16.13.0](https://docs.unity3d.com/Packages/com.unity.services.vivox@16.13//changelog/CHANGELOG.html)

- `com.unity.services.wire`: [1.6.2](https://docs.unity3d.com/Packages/com.unity.services.wire@1.6//changelog/CHANGELOG.html) to [1.7.0](https://docs.unity3d.com/Packages/com.unity.services.wire@1.7//changelog/CHANGELOG.html)

- `com.unity.formats.fbx`: [5.1.6](https://docs.unity3d.com/Packages/com.unity.formats.fbx@5.1//changelog/CHANGELOG.html) to [5.1.7](https://docs.unity3d.com/Packages/com.unity.formats.fbx@5.1//changelog/CHANGELOG.html)

- `com.autodesk.fbx`: 5.1.3 to 5.1.5

- `com.unity.terrain-tools`: [5.3.3](https://docs.unity3d.com/Packages/com.unity.terrain-tools@5.3//changelog/CHANGELOG.html) to [5.3.4](https://docs.unity3d.com/Packages/com.unity.terrain-tools@5.3//changelog/CHANGELOG.html)

- `com.unity.transport`: [2.7.4](https://docs.unity3d.com/Packages/com.unity.transport@2.7//changelog/CHANGELOG.html) to [2.7.5](https://docs.unity3d.com/Packages/com.unity.transport@2.7//changelog/CHANGELOG.html)

- `com.unity.memoryprofiler`: [1.1.12](https://docs.unity3d.com/Packages/com.unity.memoryprofiler@1.1//changelog/CHANGELOG.html) to [1.2.1](https://docs.unity3d.com/Packages/com.unity.memoryprofiler@1.2//changelog/CHANGELOG.html)

- `com.unity.ai.navigation`: [2.0.16](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0//changelog/CHANGELOG.html) to [2.0.17](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0//changelog/CHANGELOG.html)

- `com.unity.services.deployment`: [1.7.2](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.7//changelog/CHANGELOG.html) to [1.8.0](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.8//changelog/CHANGELOG.html)

- `com.unity.addressables.android`: [1.1.0](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html) to [1.1.1](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html)

- `com.unity.cloud.gltfast`: [6.14.1](https://docs.unity3d.com/Packages/com.unity.cloud.gltfast@6.14//changelog/CHANGELOG.html) to [6.21.0](https://docs.unity3d.com/Packages/com.unity.cloud.gltfast@6.21//changelog/CHANGELOG.html)

**Packages added**

- [com.unity.external-dependency-manager@2.2.0](https://docs.unity3d.com/Packages/com.unity.external-dependency-manager@2.2//changelog/CHANGELOG.html)