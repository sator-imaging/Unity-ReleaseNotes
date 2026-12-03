# Unity 6000.3.30f1 LTS
公開日時：2026年12月3日（木）10:36:13 GMT  
https://unity.com/releases/editor/whats-new/6000.3.30f1

# 6000.3.30f1 の既知の問題

- `アクセシビリティ`: [Android][GameActivity] アクセシビリティモジュールを含んだ状態で起動中にアプリがバックグラウンドに移行すると、アプリケーションが応答しなくなる（ANR）
    ([UUM-162994](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162994))

- `Mecanim アニメーション`: プレビュー中の FBX を置き換え、そのインポート設定を変更した後、アニメーションウィンドウでクリップを切り替えると、「MemoryManager::Reallocate」でクラッシュする
    ([UUM-164074](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164074))

- `マルチプレイヤー FPS/サードパーソン テンプレート`: マルチプレイヤーFPSテンプレートを使用したプロジェクトで、プレイモードに入るとmemcpyの実行時にクラッシュする
    ([UUM-151778](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-151778))

- `検索`: ドメインの再読み込み後に SearchService.Request を呼び出すと、検索データベースからメモリリークが発生する
    ([UUM-161715](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161715))

- `SRP Foundation`: デバイスを物理的に回転させた際、LogcatおよびコンソールにRenderPass関連のAndroidエラーが記録される
    ([UUM-157974](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-157974))

- `WebRequest`: Androidでネットワークが復旧した際、約20～30秒間、「Cannot resolve destination host」というエラーでUnityWebRequestが繰り返し失敗する
    ([UUM-163141](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163141))



# 6000.3.30f1 リリースノート

## 改善点

- `エディタ`: WinEditor: マネージド Bee アセンブリに署名を行う。
    (UUM-162390)



## 修正

- `Android`: OpenGL ES を使用する Adreno GPU において、シェーダーのユニフォームブロックバインディングを読み込む際の範囲外書き込みが原因で発生していた断続的なクラッシュを修正しました。
    (UUM-147815)

- `Android`: Android 17 を実行している、折りたたみ式端末を展開した状態などの大画面デバイスにおいて、プレイヤーが回転せずにほぼ正方形のウィンドウにレターボックス表示されてしまう問題を修正しました。
    ([UUM-152861](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-152861))

- `Android`: 「バックグラウンドで実行」と「予測バック機能のサポート」の両方が有効になっている場合、バックジェスチャーまたはバックボタンでバックグラウンドから復帰した後にアプリが終了してしまう問題を修正しました。
    ([UUM-159613](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159613))

- `アニメーション`: 再生中またはサンプリング済みのクリップに対して、レガシーなアニメーションコンポーネントでアニメーション処理されているオブジェクトにクリップを追加または削除した後、そのオブジェクトを破棄した際に発生していたクラッシュを修正しました。
    ([UUM-161463](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161463))

- `アセットパイプライン`: ネイティブインポーターがアセットの ScriptedImporter に置き換えられた後、ドメインの再読み込み時に発生していたクラッシュを修正しました。
    ([UUM-107764](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-107764))

- `Bug Reporter`: .NET 8.0.404 から .NET 10.0.14 へアップグレードしました。

- `Build Pipeline`: 2つのデフォルトのObjectIdentifier値を比較した際に発生していたNullReferenceExceptionを修正しました。
    ([UUM-161110](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161110))

- `ビルドシステム`: ローカルパス文字列内で `https://` を使用しようとした際に、BuildProgram がハングする問題を回避しました。
    ([UUM-131187](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-131187))

- `DX12`: バッチモードでカメラを画面にレンダリングする際のクラッシュを修正しました。
    (UUM-159254)

- `DX12`: SRP Batcher が使用する定数バッファが、GPU によってまだ使用されている間に解放されてしまう問題を修正しました。これにより、D3D12 デバッグレイヤーが有効になっている場合にクラッシュが発生していました。
    (UUM-159253)

- `DX12`: 複数のインスペクターウィンドウで開かれている D3D12 デバイスフィルター アセットを、そのうちの一つで編集した際に発生していた ArgumentOutOfRangeException エラーおよびインスペクター内のフィルターリストの形式不備を修正しました。
    ([UUM-153941](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153941))

- `エディタ`: Project Auditor の分析中など、バックグラウンドスレッドから ObjectNames.NicifyVariableName が呼び出された際に発生していた「FormatVariableName はメインスレッドからのみ呼び出せます」という例外を修正しました。
    (UUM-161327)

- `エディタ`: プレイヤー設定の `Depth および Stencil を無効にする` がエディタの UI に影響を与える問題を修正しました。
    ([UUM-133635](https://issuetracker.unity3d.com/issues/scene-tooling-becomes-whited-out-when-depth-and-stencil-is-disabled-and-color-space-is-set-to-gamma))

- `エディター`: UnityEngine をパラメータとして使用するメソッドの例外をコンソールから開いた際、誤った行が選択されてしまう問題を修正しました。
    ([UUM-136222](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-136222))

- `エディタ`: バッチモードで -openfile オプションを指定してエディタを起動した際、エラーを表示せずに終了する代わりにエディタがクラッシュする問題を修正しました。
    ([UUM-160183](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160183))

- `Editor`: ノートパソコンのスリープ、アイドル状態、またはプレイモードの切り替え後に発生する可能性があった「`CrashReporter::GetInsightsSignedUrlAsync はメインスレッドからのみ呼び出すべきです`」というエラーと、それに伴う「`Curl エラー 3: URL が拒否されました`」というスパムメッセージの表示を修正しました。
    ([UUM-143628](https://issuetracker.unity3d.com/issues/crashreporter-getinsightssignedurlasync-and-curl-error-3-url-rejected-errors-are-randomly-thrown-in-the-project))

- `エディタ`: \[Linux エディタ\] init プロセスがない Docker コンテナ内でバッチモードで実行されている CI ステップが、エディタの終了後も完了しない問題を修正しました。
    ([UUM-161363](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161363))

- `Engine Diagnostics`: Engine Diagnosticsのクラッシュレポートのアップロードに失敗した際にAndroidで発生していたクラッシュを修正しました。
    (UUM-162109)

- `Graphics`: GPUバッチスキニングモードを使用中に、スキニング済みメッシュバッファのGPUへのアップロードに失敗した際のクラッシュを回避しました。アップロードの失敗時には明確なエラーメッセージが表示されるようになり、失敗が発生したフレームではスキニング済みメッシュが正しくレンダリングされない場合があります。
    (UUM-141190)

- `グラフィックス`: GraphicsStateCollection のウォームアップ中に Direct3D 12 レンダラーで発生していた、まれなメモリ破損を修正しました。
    (UUM-153131)

- `グラフィックス`: Android 環境で sp9863a.so および mt6765.so ドライバーを使用している際、ストレージからの Vulkan PSO 読み込み時に発生していたクラッシュを修正しました。
    ([UUM-125676](https://issuetracker.unity3d.com/issues/vulkan-android-the-player-crashes-on-devices-with-sp9863a-chipset))

- `Graphics`: バッチモードでのビルド時に、マテリアル内のカスタムレンダリングキュー設定が上書きされる問題を修正しました。
    ([UUM-147947](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-147947))

- `Graphics`: RenderTextureFormatの値が範囲外である場合に、`GraphicsCaps:IsFormatSupported`で発生していたクラッシュを修正しました。
    ([UUM-158897](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158897))

- `Graphics`: 参照しているシェーダーが変更された際、Graphics State Collectionのアセットが再インポートされない問題を修正しました。

- `Graphics`: Vulkanスクラッチメモリのuse-after-freeを修正しました。
    ([UUM-151539](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-151539))

- `IL2CPP`: Windows x64 環境で、ガベージコレクタが、サスペンドされたスレッドの XMM レジスタからのみ参照されていたオブジェクトを解放してしまうことで発生していたクラッシュを修正しました。
    ([UUM-153024](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153024))

- `Linux`: プロジェクトの読み込み完了後、エディタの起動画面がエディタウィンドウの背後に表示されたままになる問題を修正しました。
    ([UUM-162098](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162098))

- `macOS`: モーダルダイアログが開いている間、バックグラウンドのエディタウィンドウがちらつく問題を修正しました。
    (UUM-160349)

- `Mono`: Windows x64 環境で、ガベージコレクタが、サスペンドされたスレッドの XMM レジスタからのみ参照されていたオブジェクトを解放してしまうことで発生していたクラッシュを修正しました。
    ([UUM-153024](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153024))

- `Mono`: 同じプラグインがより古いバージョンでエディタにバンドルされている場合、ネイティブプラグインのバージョンが読み込まれない問題を修正しました。
    ([UUM-150437](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-150437))

- `パッケージマネージャー`: 検出不可能なパッケージが Unity Registry ページに誤って表示される問題を修正しました。
    (UUM-159783)

- `パッケージマネージャー`: パッケージマネージャーウィンドウで Unity ライフサイクルの非推奨情報が正しく表示されない問題を修正しました。
    (UUM-155435)

- `パーティクル`: パーティクルのプリウォーム中にカスタムデータが無視されなくなりました。
    ([UUM-160600](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160600))

- `Physics`: Physics デバッガーウィンドウの [Info] タブで、「Solver Velocity Iterations」というラベルが切り取られて表示される問題を修正しました。
    ([UUM-161716](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161716))

- `プロファイラ`: シーンの読み込み、ドメインの再読み込み、およびプロファイラの有効化時に発生していた、プロファイラのスクリーンショットピクセルバッファのメモリリークを修正しました。

- `プロファイラ`: プレイヤーウィンドウが最小化されていたり、画面サイズが 0 であったりする場合に、プロファイラのスクリーンショットキャプチャで発生していたエラーを修正しました。

- `Profiler`: Profiler が記録中にバーストコンパイルが行われた際、エディタのメモリ使用量が過剰に増加する問題を修正しました。
    ([UUM-146460](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-146460))

- `Profiler`: キャプチャを読み込んだ後、プロファイラのサンプルに別のサンプルの名前が表示されることがある問題を修正しました。

- `Profiler`: キャプチャが無効化された後も、プロファイラのスクリーンショットキャプチャがメモリを割り当てたままになる問題を修正しました。

- `シーン/ゲームビュー`: 大規模なシーンでオクルージョンカリングを可視化する際など、シーンビューがギズモの最大頂点数を超えてギズモを描画した際に発生していたクラッシュを修正しました。
    ([UUM-153365](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153365))

- `スクリプティング`: プロジェクト内に Burst が含まれているが、コンパイルが無効になっている Mac スタンドアロン IL2CPP プレーヤー用の Xcode プロジェクトのエクスポートに関する問題を修正しました。
    (UUM-160186)

- `スクリプティング`: ファイルベースのネームスペースが考慮されていなかったことに起因するシリアライゼーションの問題を修正しました。
    ([UUM-142256](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-142256))

- `Shaders`: `CommandBuffer.SetKeyword` や `CommandBuffer.DispatchCompute` などのコマンドが記録された後に、コンピュートシェーダーまたはレイトレーシングシェーダーが破棄されたコマンドバッファを実行した際に発生するクラッシュを修正しました。
    ([UUM-161535](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161535))

- `Shaders`: 以前、別のプロパティ型で使用されていた無効なプロパティ ID を指定して `Shader.SetGlobalVectorArray` を呼び出した際に発生していたアサーション違反を修正しました。
    ([UUM-161397](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161397))

- `Shaders`: シェーダーパスがフラグメント専用のキーワード（例：キーワード付き `#pragma target 5.0`）に対してターゲット値を指定し、かつ GPU Resident Drawer が有効になっている場合に、Metal 上でエディタがクラッシュする問題を修正しました。
    (UUM-156494)

- `Shaders`: シャドウキャスターのシェーダーバリアントが、描画される前にコンパイルされることで発生していた、シーン読み込み中のフレームタイムの急上昇を修正しました。
    ([UUM-139592](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-139592))

- `SRP Core`: プロジェクトのビルド時に、`Hidden/Core/DebugOccluder` からのシェーダー警告がコンソールに表示される問題を修正しました。
    ([UUM-159421](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159421))

- `SRP Core`: カメラの「Volume Trigger」がカメラとは異なる GameObject である場合、レンダリングデバッガーの「Volume」パネルにボリュームデータが表示されない問題を修正しました。
    ([UUM-160872](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160872))

- `TextMeshPro`: TMPモバイルSDFシェーダー内のデバッグシンボルプラグマによって引き起こされていた、Addressablesバンドルのハッシュ値が非決定論的になる問題を修正しました。
    ([UUM-153225](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153225))

- `UI Toolkit`: `Translate`のUXML属性値において、X成分とY成分が等しい場合にZ成分が失われる問題を修正しました。
    ([UUM-159483](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159483))

- `UI Toolkit`: reorderMode が Animated に設定されているタッチデバイスで、複数本の指を使用して ListView アイテムの順序を変更する際、アイテムが画面上に固まってしまう問題を修正しました。
    ([UUM-117689](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-117689))

- `UI Toolkit`: 後の「&lt;style&gt;」要素が同じクラスを上書きしている場合、SVG インポート時に前の「&lt;style&gt;」要素の fill が使用される問題を修正しました。
    ([UUM-161453](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161453))

- `VFX Graph`: エディタ実行中にオブジェクトが破棄される際、GPUがクラッシュする可能性がある問題を追加しました。
    (UUM-159682)

- `Video`: 複数のウェブカメラセッションを開いた際に発生する可能性のあるクラッシュを修正しました。
    (UUM-155060)

- `WebGL`: WebGPUにおいて、ソーステクスチャ形式と宛先形式が異なる場合の非同期GPUリードバックに関する問題を修正しました。
    (UUM-161129)

- `Windows`: 韓国語IMEでテキストを入力中にキーを押し続けていると、Windows Playerでのマウスおよびキーボード入力の遅延が徐々に大きくなる問題を修正しました。
    ([UUM-160091](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160091))

- `XR`: ヘッドセットがスリープ状態になったり、システムメニューが開かれたりした後、アプリケーションがフォーカスを回復した際に、XRアプリのビューがトラッキング原点に固定され、その場でフリーズしてしまうことがありました。
    ([UUM-139700](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-139700))




## 6000.3.30f1 におけるパッケージの変更点

## 更新されたパッケージ

- `com.unity.formats.alembic`: [2.4.7](https://docs.unity3d.com/Packages/com.unity.formats.alembic@2.4//changelog/CHANGELOG.html) から [2.5.0](https://docs.unity3d.com/Packages/com.unity.formats.alembic@2.5//changelog/CHANGELOG.html) へ

- `com.unity.mobile.android-logcat`: [1.4.7](https://docs.unity3d.com/Packages/com.unity.mobile.android-logcat@1.4//changelog/CHANGELOG.html) から [1.5.0](https://docs.unity3d.com/Packages/com.unity.mobile.android-logcat@1.5//changelog/CHANGELOG.html)

- `com.unity.performance.profile-analyzer`: [1.4.2](https://docs.unity3d.com/Packages/com.unity.performance.profile-analyzer@1.4//changelog/CHANGELOG.html) から [1.5.0](https://docs.unity3d.com/Packages/com.unity.performance.profile-analyzer@1.5//changelog/CHANGELOG.html)

- `com.unity.recorder`: [5.1.7](https://docs.unity3d.com/Packages/com.unity.recorder@5.1//changelog/CHANGELOG.html) から [5.1.8](https://docs.unity3d.com/Packages/com.unity.recorder@5.1//changelog/CHANGELOG.html) へ

- `com.unity.services.authentication`: [3.8.1](https://docs.unity3d.com/Packages/com.unity.services.authentication@3.8//changelog/CHANGELOG.html) から [3.9.0](https://docs.unity3d.com/Packages/com.unity.services.authentication@3.9//changelog/CHANGELOG.html) へ

- `com.unity.services.core`: [1.18.0](https://docs.unity3d.com/Packages/com.unity.services.core@1.18//changelog/CHANGELOG.html) から [1.19.0](https://docs.unity3d.com/Packages/com.unity.services.core@1.19//changelog/CHANGELOG.html)

- `com.unity.services.friends`: [1.4.0](https://docs.unity3d.com/Packages/com.unity.services.friends@1.4//changelog/CHANGELOG.html) から [1.4.1](https://docs.unity3d.com/Packages/com.unity.services.friends@1.4//changelog/CHANGELOG.html) へ

- `com.unity.services.leaderboards`: [2.3.4](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.3//changelog/CHANGELOG.html) から [2.3.5](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.3//changelog/CHANGELOG.html) へ

- `com.unity.services.wire`: [1.6.2](https://docs.unity3d.com/Packages/com.unity.services.wire@1.6//changelog/CHANGELOG.html) から [1.7.0](https://docs.unity3d.com/Packages/com.unity.services.wire@1.7//changelog/CHANGELOG.html) へ

- `com.unity.settings-manager`: [2.1.1](https://docs.unity3d.com/Packages/com.unity.settings-manager@2.1//changelog/CHANGELOG.html) から [2.1.2](https://docs.unity3d.com/Packages/com.unity.settings-manager@2.1//changelog/CHANGELOG.html)

- `com.unity.formats.fbx`: [5.1.6](https://docs.unity3d.com/Packages/com.unity.formats.fbx@5.1//changelog/CHANGELOG.html) から [5.1.7](https://docs.unity3d.com/Packages/com.unity.formats.fbx@5.1//changelog/CHANGELOG.html) へ

- `com.autodesk.fbx`: 5.1.3 から 5.1.5 へ

- `com.unity.transport`: [2.7.4](https://docs.unity3d.com/Packages/com.unity.transport@2.7//changelog/CHANGELOG.html) から [2.7.5](https://docs.unity3d.com/Packages/com.unity.transport@2.7//changelog/CHANGELOG.html)

- `com.unity.memoryprofiler`: [1.2.0](https://docs.unity3d.com/Packages/com.unity.memoryprofiler@1.2//changelog/CHANGELOG.html) から [1.2.1](https://docs.unity3d.com/Packages/com.unity.memoryprofiler@1.2//changelog/CHANGELOG.html)

- `com.unity.ai.navigation`: [2.0.16](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0//changelog/CHANGELOG.html) から [2.0.17](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0//changelog/CHANGELOG.html)

- `com.unity.services.deployment`: [1.7.2](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.7//changelog/CHANGELOG.html) から [1.8.0](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.8//changelog/CHANGELOG.html) へ

- `com.unity.dt.app-ui`: [2.3.1](https://docs.unity3d.com/Packages/com.unity.dt.app-ui@2.3//changelog/CHANGELOG.html) から [2.3.3](https://docs.unity3d.com/Packages/com.unity.dt.app-ui@2.3//changelog/CHANGELOG.html)

- `com.unity.addressables.android`: [1.1.0](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html) から [1.1.1](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html) へ

- `com.unity.polyspatial`: [3.3.1](https://docs.unity3d.com/Packages/com.unity.polyspatial@3.3//changelog/CHANGELOG.html) から [3.4.1](https://docs.unity3d.com/Packages/com.unity.polyspatial@3.4//changelog/CHANGELOG.html) へ

- `com.unity.polyspatial.visionos`: [3.3.1](https://docs.unity3d.com/Packages/com.unity.polyspatial.visionos@3.3//changelog/CHANGELOG.html) から [3.4.1](https://docs.unity3d.com/Packages/com.unity.polyspatial.visionos@3.4//changelog/CHANGELOG.html) へ

- `com.unity.polyspatial.xr`: [3.3.1](https://docs.unity3d.com/Packages/com.unity.polyspatial.xr@3.3//changelog/CHANGELOG.html) から [3.4.1](https://docs.unity3d.com/Packages/com.unity.polyspatial.xr@3.4//changelog/CHANGELOG.html)

- `com.unity.polyspatial.extensions`: [3.3.1](https://docs.unity3d.com/Packages/com.unity.polyspatial.extensions@3.3//changelog/CHANGELOG.html) から [3.4.1](https://docs.unity3d.com/Packages/com.unity.polyspatial.extensions@3.4//changelog/CHANGELOG.html) へ

- `com.unity.xr.visionos`: [3.3.1](https://docs.unity3d.com/Packages/com.unity.xr.visionos@3.3//changelog/CHANGELOG.html) から [3.4.1](https://docs.unity3d.com/Packages/com.unity.xr.visionos@3.4//changelog/CHANGELOG.html) へ

- `com.unity.ext.flatsharp`: [2.0.1](https://docs.unity3d.com/Packages/com.unity.ext.flatsharp@2.0//changelog/CHANGELOG.html) から [2.0.3](https://docs.unity3d.com/Packages/com.unity.ext.flatsharp@2.0//changelog/CHANGELOG.html) へ

- `com.unity.web.stripping-tool`: [1.4.0](https://docs.unity3d.com/Packages/com.unity.web.stripping-tool@1.4//changelog/CHANGELOG.html) から [1.4.1](https://docs.unity3d.com/Packages/com.unity.web.stripping-tool@1.4//changelog/CHANGELOG.html)

- `com.unity.cloud.gltfast`: [6.14.1](https://docs.unity3d.com/Packages/com.unity.cloud.gltfast@6.14//changelog/CHANGELOG.html) から [6.21.0](https://docs.unity3d.com/Packages/com.unity.cloud.gltfast@6.21//changelog/CHANGELOG.html) へ

**追加されたパッケージ**

- [com.unity.external-dependency-manager@2.2.0](https://docs.unity3d.com/Packages/com.unity.external-dependency-manager@2.2//changelog/CHANGELOG.html)