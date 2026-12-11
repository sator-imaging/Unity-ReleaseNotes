# Unity 6000.0.87f1 LTS
公開日時：2026年12月10日（木）09:21:47 GMT  
https://unity.com/releases/editor/whats-new/6000.0.87f1

# 6000.0.87f1 の既知の問題

- `シェーダーシステム`: SceneManager.LoadSceneAsync を使用してシーンを繰り返し切り替えると、プレイヤーが永久に応答しなくなる
    ([UUM-156125](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-156125))



# 6000.0.87f1 リリースノート

## 改善点

- `エディタ`: WinEditor: 管理対象の Bee アセンブリに署名を行う。
    (UUM-162390)

- `Mono`: ランタイム統計が無効になっている場合、JIT フェーズのタイミング処理をスキップすることで、JIT コンパイルのオーバーヘッドを低減した。
    (UUM-158476)



## 変更点

- `Text`: FreeType をバージョン 2.15.0 に更新しました。これにより、macOS での Apple Color Emoji グリフのミラーリングがサポートされ、「Hinted Smooth」および「OS Default」フォントレンダリングモードでのテキストのレンダリング方法が若干変更されました。

- `XR`: `UnityEngine.XR.InputDevices.deviceDisconnected` および `UnityEngine.XR.InputDevices.deviceConnected`、ならびにレガシーな `XRNode` のトラッキング喪失通知は、デバイスが依然として存在している場合、アプリケーションの一時停止/再開を跨いで発火しなくなりました。 `InputDevice` ハンドルは、一時停止/再開後も無効になることなく有効なまま維持されるようになりました。再開時にこれらのコールバックを使用してハンドルを再取得したり、デバイスの状態を再適用したりしていた場合は、代わりに `OnApplicationPause` または `Application.focusChanged` を使用してください。



## 修正点

- `Android`: Bouncy Castle をアップグレードしました（1.70 から 1.86 へ）。Keystore Manager によって作成される新しい署名キーは、2048ビットのRSAとSHA1withRSAの代わりに、4096ビットのRSAとSHA256withRSAを使用します。既存の鍵は変更されません。
    (UUM-156925)

- `Android`: 「バックグラウンドで実行」と「予測バック機能のサポート」の両方が有効になっている場合、バックグラウンドから復帰した後に「戻る」ジェスチャやボタンでアプリが終了してしまう問題を修正しました。
    ([UUM-159613](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159613))

- `Android`: eMudhraの中間証明書のセキュリティ上の脆弱性を修正するため、OpenJDKを17.0.18+8から17.0.21+9に更新しました。
    ([UUM-158390](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158390))

- `アセットパイプライン`: アセットのインポート中に「ファイルの開くに失敗しました」ダイアログで「キャンセル」を選択した際に発生していたクラッシュを修正しました。
    ([UUM-160151](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160151))

- `Bug Reporter`: .NET 8.0.404 から .NET 10.0.14 へアップグレードしました。

- `Build Pipeline`: 2 つのデフォルトの ObjectIdentifier 値を比較した際に発生していた NullReferenceException を修正しました。
    ([UUM-161110](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161110))

- `ビルドシステム`: ローカルパス文字列内で `https://` を使用しようとした際に、`BuildProgram` がハングする問題を回避しました。
    ([UUM-131187](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-131187))

- `エディタ`: Project Auditorの分析中など、バックグラウンドスレッドからObjectNames.NicifyVariableNameが呼び出された際に発生していた「FormatVariableNameはメインスレッドからのみ呼び出せる」という例外を修正しました。
    (UUM-161327)

- `エディター`: macOS でエディターを終了する際に発生することがあった断続的なクラッシュを修正しました。
    ([UUM-160348](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160348))

- `エディタ`: UnityEngine をパラメータとして使用するメソッドの例外をコンソールから開いた際、誤った行が選択される問題を修正しました。
    ([UUM-136222](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-136222))

- `エディタ`: バッチモードで `-openfile` オプションを指定してエディタを起動した際、エラーを表示して終了する代わりにエディタがクラッシュする問題を修正しました。
    ([UUM-160183](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160183))

- `Editor`: レンダリンググラフが有効な状態で、キューブマップを宛先とするレンダリングリクエストで何も表示されない問題を修正しました。
    (UUM-147726)

- `エディタ`: ドメインのリロード中に、CloudJob ワーカースレッドの ujob_execute_job でエディタがクラッシュし、次のドメインリロード時にハングアップすることがある問題を修正しました。ドメインリロード中に Analytics が再起動し、その最初にキューに入れられたジョブが、再起動前のジョブに依存している可能性があるためです。
    ([UUM-158326](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158326))

- `Editor`: ノートパソコンのスリープ、アイドル状態、またはプレイモードの切り替え後に発生する可能性があった「`CrashReporter::GetInsightsSignedUrlAsync はメインスレッドからのみ呼び出すべきです`」というエラーと、それに伴う「`Curl error 3: URL rejected`」というスパムメッセージの表示を修正しました。
    ([UUM-143628](https://issuetracker.unity3d.com/issues/crashreporter-getinsightssignedurlasync-and-curl-error-3-url-rejected-errors-are-randomly-thrown-in-the-project))

- `Engine Diagnostics`: ANRレポートは、応答を停止したプロセスの最後のセッションに紐付けられるようになりました。
    (UUM-157717)

- `Engine Diagnostics`: Androidにおいて、Engine Diagnosticsのクラッシュレポートのアップロードに失敗した際に発生していたクラッシュを修正しました。
    (UUM-162109)

- `Engine Diagnostics`: Android アプリが起動時に余分なセッションを報告し、最初のセッションを無効なタイムスタンプで終了させてしまう問題を修正しました。
    (UUM-157715)

- `GI`: macOS で Unity Compute ライトベーカーを使用する際、プローブのオクルージョンが正しくベイクされない問題を修正しました。
    ([UUM-160178](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160178))

- `Graphics`: GPUバッチスキニングモードを使用中に、スキニング済みメッシュバッファのGPUへのアップロードに失敗した際のクラッシュを回避しました。 アップロードに失敗した場合は明確なエラーメッセージが表示されるようになり、失敗が発生したフレームではスキニング済みメッシュが正しくレンダリングされない場合があります。
    (UUM-141190)

- `Graphics`: sp9863a および mt6765.so ドライバーを使用している Android 環境で、ストレージからの Vulkan PSO 読み込み時に発生していたクラッシュを修正しました。so および mt6765.so ドライバー。
    ([UUM-125676](https://issuetracker.unity3d.com/issues/vulkan-android-the-player-crashes-on-devices-with-sp9863a-chipset))

- `Graphics`: Direct3D 12 グラフィックス API を使用しているエディタで RenderDoc を読み込んだ際に、コンソールにアサーションエラーが記録される問題を修正しました。
    (UUM-115796)

- `Graphics`: スキン付きメッシュに対して GraphicsState.SetMeshData で作成された GraphicsStateCollection をウォームアップすると、描画と一致しないパイプラインが生成され、Vulkan での初回描画時にそのパイプラインが依然として生成されてしまう問題を修正しました。
    (UUM-156721)

- `Graphics`: 範囲外の `RenderTextureFormat` 値を使用して `RenderTexture` を作成した際、`GraphicsCaps:IsFormatSupported` で発生していたクラッシュを修正しました。
    ([UUM-158897](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158897))

- `Graphics`: Vulkan スクラッチメモリの「use-after-free」問題を修正しました。
    ([UUM-151539](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-151539))

- `IL2CPP`: スレッドオブジェクトのメモリが、そのスレッドの終了後もガベージコレクタによって保持され続ける可能性があった問題を修正しました。
    ([UUM-149541](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-149541))

- `Linux`: プロジェクトの読み込み中にウィンドウマネージャがエディタの起動画面を閉じた際に、Linux でクラッシュする問題を修正しました。
    ([UUM-132175](https://issuetracker.unity3d.com/issues/linux-crash-on-editorlaunchscreen-platformeditorlaunchscreen-setprogress-when-opening-a-project))

- `Mono`: 同じプラグインがより古いバージョンでエディタにバンドルされている場合、ネイティブプラグインのバージョンが読み込まれない問題を修正しました。
    ([UUM-150437](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-150437))

- `Networking`: libcurl ライブラリを 8.23.0 に更新しました。

- `Physics`: Physics Debugger ウィンドウの [Info] タブで、「Solver Velocity Iterations」というラベルが切り取られて表示される問題を修正しました。
    ([UUM-161716](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161716))

- `プロファイラ`: プロファイラが記録中にバーストコンパイルが行われる際、エディタのメモリ使用量が過剰に増加する問題を修正しました。
    ([UUM-146460](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-146460))

- `Profiler`: GraphicsStateCollection の割り当てに関連する「Unrooted Allocations」のラベル表示を修正しました。
    ([UUM-139555](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-139555))

- `シーン/ゲームビュー`: 大規模なシーンでオクルージョンカリングを可視化する際など、シーンビューがギズモの最大頂点数を超えてギズモを描画した際に発生していたクラッシュを修正しました。
    ([UUM-153365](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153365))

- `スクリプティング`: プロジェクト内に Burst が含まれているが、コンパイルが無効になっている Mac スタンドアロン版 IL2CPP プレーヤーの Xcode プロジェクトのエクスポートに関する問題を修正しました。
    (UUM-160186)

- `セキュリティ`: メモリ割り当てに失敗した際にHarfBuzzで発生するヌルポインタ参照により、テキストシェーピングでクラッシュする可能性があった問題を修正しました。
    (UUM-153188)

- `シェーダー`: エディタでのキーワードのオーバーライドを防ぐよう、マテリアルプロパティを調整しました。
    ([UUM-133561](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-133561))

- `Shaders`: エディタでのキーワードのオーバーライドを防ぐため、マテリアルプロパティの検証を強化しました。
    ([UUM-76775](https://issuetracker.unity3d.com/issues/material-dot-enablekeyword-method-has-no-effect-on-the-material-when-calling-it-on-the-manually-instanced-material))

- `Shaders`: 以前、別のプロパティ型で使用されていた無効なプロパティ ID を使用して Shader.SetGlobalVectorArray を呼び出した際に発生していたアサーション違反を修正しました。
    ([UUM-161397](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161397))

- `Shaders`: シェーダーパスがフラグメント専用のキーワード（例：キーワード付き `#pragma target 5.0`）に対してターゲットを指定し、かつ GPU Resident Drawer が有効になっている場合に、Metal 上でエディタがクラッシュする問題を修正しました。
    (UUM-156494)

- `Shaders`: シャドウキャスターのシェーダーバリアントが、描画される前にコンパイルされてしまうことで発生していた、シーン読み込み中のフレームタイムの急上昇を修正しました。
    ([UUM-139592](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-139592))

- `SRP Core`: プロジェクトのビルド時に、`Hidden/Core/DebugOccluder` からのシェーダー警告がコンソールに表示される問題を修正しました。
    ([UUM-159421](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159421))

- `Text`: 不正な形式の可変フォントを読み込んだ際に、範囲外読み取りを引き起こす可能性のある FreeType の脆弱性 \(CVE-2026-23865\) を修正しました。
    ([UUM-140975](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-140975))

- `Text`: パッケージに格納された動的フォントアセットについて、ビルド時に動的データをクリアするように設定されていた場合でも、アトラスおよびグリフデータがプレイヤービルドに残ってしまう問題を修正しました。
    ([UUM-153199](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153199))

- `TextCore`: フォントファイルのパスからフォントアセットを作成する際、FontAsset.CreateFontAsset が「フォントフェイスを読み込めません」という警告を記録していた問題を修正しました。
    (UUM-163347)

- `TextMeshPro`: TMP Essential Resources をインポートした後、TMP Importer ウィンドウを閉じると発生することがあった「TextMesh Pro Essential Resources が欠落しています」というエラーを修正しました。
    ([UUM-147231](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-147231))

- `uGUI`: CanvasRenderer.absoluteDepth および Graphic.depth が -1 を返す問題、および別の Canvas に再親付けされたフレームでレイキャストが Graphic を検出できない問題を修正しました。
    ([UUM-159099](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159099))

- `URP`: ピクセルパーフェクトカメラが投影設定を上書きした際に表示されるカメラインスペクターのメッセージの誤りを修正しました。
    ([UUM-161661](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161661))

- `VFX Graph`: エディタ実行中にオブジェクトが破棄される際、GPUがクラッシュする可能性がある問題を追加しました。
    (UUM-159682)

- `Windows`: Windowsエディタに同梱されているソースジェネレータDLLにデジタル署名が行われていなかったため、スクリプトのコンパイル中にSmart App Controlによってブロックされていた問題を修正しました。
    ([UUM-163628](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163628))

- `XR`: ヘッドセットがスリープ状態になったり、システムメニューが開かれたりした後、アプリケーションがフォーカスを回復した際に、XRアプリビューがトラッキング原点に固定され、その場でフリーズしてしまうことがありました。
    ([UUM-139700](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-139700))




## 6000.0.87f1 におけるパッケージの変更点

## 更新されたパッケージ

- `com.unity.collab-proxy`: [2.14.0](https://docs.unity3d.com/Packages/com.unity.collab-proxy@2.14//changelog/CHANGELOG.html) から [2.15.0](https://docs.unity3d.com/Packages/com.unity.collab-proxy@2.15//changelog/CHANGELOG.html) へ

- `com.unity.formats.alembic`: [2.4.7](https://docs.unity3d.com/Packages/com.unity.formats.alembic@2.4//changelog/CHANGELOG.html) から [2.5.0](https://docs.unity3d.com/Packages/com.unity.formats.alembic@2.5//changelog/CHANGELOG.html)

- `com.unity.mobile.android-logcat`: [1.4.7](https://docs.unity3d.com/Packages/com.unity.mobile.android-logcat@1.4//changelog/CHANGELOG.html) から [1.5.0](https://docs.unity3d.com/Packages/com.unity.mobile.android-logcat@1.5//changelog/CHANGELOG.html) へ

- `com.unity.performance.profile-analyzer`: [1.4.2](https://docs.unity3d.com/Packages/com.unity.performance.profile-analyzer@1.4//changelog/CHANGELOG.html) から [1.5.0](https://docs.unity3d.com/Packages/com.unity.performance.profile-analyzer@1.5//changelog/CHANGELOG.html) へ

- `com.unity.recorder`: [5.1.7](https://docs.unity3d.com/Packages/com.unity.recorder@5.1//changelog/CHANGELOG.html) から [5.1.8](https://docs.unity3d.com/Packages/com.unity.recorder@5.1//changelog/CHANGELOG.html) へ

- `com.unity.remote-config`: [4.2.5](https://docs.unity3d.com/Packages/com.unity.remote-config@4.2//changelog/CHANGELOG.html) から [4.3.0](https://docs.unity3d.com/Packages/com.unity.remote-config@4.3//changelog/CHANGELOG.html) へ

- `com.unity.services.core`: [1.18.0](https://docs.unity3d.com/Packages/com.unity.services.core@1.18//changelog/CHANGELOG.html) から [1.19.1](https://docs.unity3d.com/Packages/com.unity.services.core@1.19//changelog/CHANGELOG.html)

- `com.unity.services.friends`: [1.3.0](https://docs.unity3d.com/Packages/com.unity.services.friends@1.3//changelog/CHANGELOG.html) から [1.4.1](https://docs.unity3d.com/Packages/com.unity.services.friends@1.4//changelog/CHANGELOG.html)

- `com.unity.services.leaderboards`: [2.3.3](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.3//changelog/CHANGELOG.html) から [2.3.5](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.3//changelog/CHANGELOG.html) へ

- `com.unity.services.vivox`: [16.10.0](https://docs.unity3d.com/Packages/com.unity.services.vivox@16.10//changelog/CHANGELOG.html) から [16.13.0](https://docs.unity3d.com/Packages/com.unity.services.vivox@16.13//changelog/CHANGELOG.html)

- `com.unity.services.wire`: [1.6.2](https://docs.unity3d.com/Packages/com.unity.services.wire@1.6//changelog/CHANGELOG.html) から [1.7.0](https://docs.unity3d.com/Packages/com.unity.services.wire@1.7//changelog/CHANGELOG.html)

- `com.unity.formats.fbx`: [5.1.6](https://docs.unity3d.com/Packages/com.unity.formats.fbx@5.1//changelog/CHANGELOG.html) から [5.1.7](https://docs.unity3d.com/Packages/com.unity.formats.fbx@5.1//changelog/CHANGELOG.html)

- `com.autodesk.fbx`: 5.1.3 から 5.1.5 へ

- `com.unity.terrain-tools`: [5.3.3](https://docs.unity3d.com/Packages/com.unity.terrain-tools@5.3//changelog/CHANGELOG.html) から [5.3.4](https://docs.unity3d.com/Packages/com.unity.terrain-tools@5.3//changelog/CHANGELOG.html) へ

- `com.unity.transport`: [2.7.4](https://docs.unity3d.com/Packages/com.unity.transport@2.7//changelog/CHANGELOG.html) から [2.7.5](https://docs.unity3d.com/Packages/com.unity.transport@2.7//changelog/CHANGELOG.html) へ

- `com.unity.memoryprofiler`: [1.1.12](https://docs.unity3d.com/Packages/com.unity.memoryprofiler@1.1//changelog/CHANGELOG.html) から [1.2.1](https://docs.unity3d.com/Packages/com.unity.memoryprofiler@1.2//changelog/CHANGELOG.html)

- `com.unity.ai.navigation`: [2.0.16](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0//changelog/CHANGELOG.html) から [2.0.17](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0//changelog/CHANGELOG.html) へ

- `com.unity.services.deployment`: [1.7.2](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.7//changelog/CHANGELOG.html) から [1.8.0](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.8//changelog/CHANGELOG.html)

- `com.unity.addressables.android`: [1.1.0](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html) から [1.1.1](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html) へ

- `com.unity.cloud.gltfast`: [6.14.1](https://docs.unity3d.com/Packages/com.unity.cloud.gltfast@6.14//changelog/CHANGELOG.html) から [6.21.0](https://docs.unity3d.com/Packages/com.unity.cloud.gltfast@6.21//changelog/CHANGELOG.html) へ

**追加されたパッケージ**

- [com.unity.external-dependency-manager@2.2.0](https://docs.unity3d.com/Packages/com.unity.external-dependency-manager@2.2//changelog/CHANGELOG.html)