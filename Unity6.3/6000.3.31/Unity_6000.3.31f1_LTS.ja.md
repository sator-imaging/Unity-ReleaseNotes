# Unity 6000.3.31f1 LTS
公開日時：2026年12月17日（木）11:29:48 GMT  
https://unity.com/releases/editor/whats-new/6000.3.31f1

# 6000.3.31f1 の既知の問題

- `Content Build`: 「メッシュデータの最適化」が有効になっている場合、Addressables ビルドにおいて、マテリアルに必要なメッシュの頂点データが削除されてしまう
    ([UUM-167223](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-167223))

- `マルチプレイヤー FPS/サードパーソン テンプレート`: マルチプレイヤーFPSテンプレートを使用しているプロジェクトで、プレイモードに入るとmemcpyの処理中にクラッシュする
    ([UUM-151778](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-151778))

- `SRP Foundation`: デバイスを物理的に回転させた際、LogcatおよびコンソールにRenderPass関連のAndroidエラーが記録される
    ([UUM-157974](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-157974))



# 6000.3.31f1 リリースノート

## 機能

- `パッケージマネージャー`: プロジェクト設定に「クローズドネットワーク環境」設定が追加されました。これにより、パッケージのエンタイトルメントをバイパスするユーザーは、パッケージ署名の検証を無効にできます。

- `パッケージマネージャー`: アセットストアの UPM パッケージの非推奨バージョンが、パッケージマネージャーウィンドウからインストール可能になりました。

- `パッケージマネージャー`: クローズドネットワークのユーザーが、パッケージの「信頼」メッセージを無効にするクローズドネットワーク専用のプロジェクト設定を有効にすると、すべてのパッケージが「信頼外」とみなされます。



## APIの変更

- `エディタ`: 追加: UNITY_DISPLAY_ORIENTATION_PRETRANSFORM 値を公開するために、SystemInfo.currentSwapChainPreTransform を追加しました。
    (UUM-154867)



## 修正

- `アクセシビリティ`: GameActivity エントリポイントとアクセシビリティモジュールを使用する Android アプリが、起動中にバックグラウンドに移行した際に応答しなくなる（ANR）問題を修正しました。
    ([UUM-162994](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162994))

- `Android`: OpenGLES を使用中に、使用されていないセカンダリディスプレイへの表示を試みた際、Samsung Exynos 搭載デバイスでクラッシュする問題を修正しました。
    ([UUM-163428](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163428))

- `Android`: Java4Shell（CVE-2026-114938）を修正するため、OpenJDKを17.0.21+9から17.0.21.1+2に更新しました。
    ([UUM-162242](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162242))

- `Animation`: レガシークリップに、プロパティ名が空または不明な Transform カーブが含まれている場合に、AnimationClip.SampleAnimation で発生していたクラッシュを修正しました。
    ([UUM-161382](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161382))

- `Animation`: PlayableGraphで使用されているモデルのアニメーションクリップを再インポートした後、そのクリップを削除した際にエディタがクラッシュする問題を修正しました。
    ([UUM-164354](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164354))

- `アセットパイプライン`: アセットのインポート中に「ファイルの開く操作に失敗しました」ダイアログで [キャンセル] を選択した際に発生していたクラッシュを修正しました。
    ([UUM-160151](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160151))

- `アセットパイプライン`: プロジェクト内の \[InitializeOnLoadMethod\] が AssetDatabase.CreateAsset である場合に、スタンドアロン・プロファイラーが起動時にクラッシュする問題を修正しました。
    ([UUM-162082](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162082))

- `DX12`: D3D12 デバイス フィルター インスペクターを修正し、インスペクターの幅が狭い場合でも、「パフォーマンスと機能メトリクス」ヘッダーがセクションの範囲を超えて表示されなくなるようにしました。
    ([UUM-155240](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-155240))

- `エディター`: すでに署名済みの netcorerun バイナリを使用するようにしました。
    ([UUM-163604](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163604))

- `Graphics`: `ObjectDispatcher` によるコンポーネントの有効化/無効化の追跡。
    ([UUM-145787](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-145787))

- `Graphics`: ディスクリートGPUでのパフォーマンスを向上させるため、GPUスキニングの中間バッファがGPUメモリ上に確実に配置されるようにしました。
    ([UUM-132599](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-132599))

- `Graphics`: レンダリングデバッガーでミップマップストリーミングのデバッグビューを有効にするとマテリアルが変更され、プロジェクトの保存時に不変のパッケージアセットが変更されたという警告が表示される問題を修正しました。
    ([UUM-161534](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161534))

- `Graphics`: サポートされていない MSAA のバックバッファへの自動解決により発生していた GLES レンダリングパスの失敗を修正しました。
    (UUM-152645)

- `Graphics`: Vulkan を使用してアプリをバックグラウンド化した際、サーフェスが解放されず、surfaceDestroyed がエンジンのコールバックを待機していたために UI スレッドで数秒間停止する問題を修正しました。
    ([UUM-149425](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-149425))

- `入力システム`: 入力システムを使用しているプロジェクトにおいて、ショートカットから起動した際に、Windowsのエディタおよびプレーヤーが起動時にフリーズする問題を修正しました。
    ([UUM-161892](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161892))

- `Linux`: エディタがソフトウェア OpenGL レンダリング \(Mesa llvmpipe\) を使用している場合、エディタウィンドウを閉じた後に発生することがあったクラッシュを修正しました。
    (UUM-162541)

- `マルチプレイヤー`: マルチプレイヤープレイモードの仮想プレイヤーがアクティブな状態でプレイモードに入ると、スプライトアトラスモードが「ビルド時のみパック」に設定されている場合でも、すべてのスプライトアトラスがパックされてしまう問題を修正しました。

- `マルチプレイヤー`: プレイモードのシナリオがアクティブな状態でエディタを再起動した際、`PlayModeUserSettings` がエラーを発生させる問題を修正しました。
    (UUM-126255)

- `ネットワーク`: オフライン中にホスト名の解決に失敗した場合、ネットワーク接続が復旧してから最大30秒間、UnityWebRequestが「Cannot resolve destination host」エラーで失敗する問題を修正しました。
    ([UUM-163141](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163141))

- `パッケージマネージャー`: 新しいアセットを追加した状態でエクスポートウィンドウを再度開いた際、選択内容が更新されるようになりました。
    ([UUM-161369](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161369))

- `パッケージマネージャー`: 同一マシン上の複数の Unity インスタンスが同時にパッケージマネージャーを使用した場合、パッケージリストの照会において、サードパーティのレジストリにあるパッケージが「未インストール」と報告されたり、表示されなくなったりする問題を修正しました。
    (UUM-156508)

- `Physics`: Physics.ContactModifyEvent が、衝突の接触点の一部（すべてではない）を無視した場合に、「一方向」または「二方向」の摩擦設定でクラッシュが発生する問題を修正しました。
    ([UUM-161320](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161320))

- `Physics`: `MeshCollider.convex` を設定した際、無効化された MeshCollider コンポーネントがシミュレーション内に再び含まれてしまう問題を修正しました。
    ([UUM-163089](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163089))

- `スクリプティング`: ExecutionContext.SuppressFlow ブロック内で、キャンセル可能な CancellationToken を持つ Awaitable メソッドが呼び出された際に発生していた InvalidOperationException を修正しました。
    ([UUM-162760](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162760))

- `検索`: プロジェクト内で、不透明な Color フィールドに対して「同じプロパティ値を検索」を実行した際に結果が返されない問題を修正しました。
    ([UUM-163396](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163396))

- `Security`: メモリ割り当てに失敗した際に、HarfBuzz での null ポインタ参照によって引き起こされるテキストシェーピング時のクラッシュの可能性を修正しました。
    (UUM-153188)

- `Shadergraph`: UI ToolkitのShader Graphにおいて、再生モードに入った後にノードのプレビューが表示されなくなる問題を修正しました。
    ([UUM-163950](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163950))

- `Shaders`: 親のマテリアルバリアントでキーワードプロパティの変更を元に戻した後、子マテリアルバリアントでそのキーワードが有効なままになる問題を修正しました。
    ([UUM-161506](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161506))

- `SRP Core`: `targetTexture`のサイズが変更された際に、ポストプロセッシングの出力が切り取られてしまう問題を修正しました。
    ([UUM-145833](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-145833))

- `SRP Core`: 異なるモードのボリュームを複数選択した際、ボリュームインスペクタモードのフィールドに、混合値を表すダッシュではなく単一の値が表示される問題を修正しました。
    ([UUM-163671](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163671))

- `Text`: パッケージに保存された動的フォントアセットについて、ビルド時に動的データをクリアするように設定されていた場合でも、プレイヤービルド内でアトラスおよびグリフデータが保持されてしまう問題を修正しました。
    ([UUM-153199](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-153199))

- `TextCore`: フォントファイルのパスからフォントアセットを作成する際、FontAsset.CreateFontAsset が「Unable to load font face」という警告を記録していた問題を修正しました。
    (UUM-163347)

- `TextMeshPro`: フォントアセットに太字の書体が含まれていない場合、ドメインの再読み込み後に、太字のフォントスタイルが設定された TextMeshPro テキストのオーバーフローモードが「Ellipsis」から「Truncate」に切り替わり、警告が記録される問題を修正しました。
    ([UUM-133951](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-133951))

- `uGUI`: CanvasRenderer.absoluteDepth および Graphic.depth が -1 を返す問題、および別の Canvas に再親付けされたフレームにおいて、レイキャストが Graphic を検出できない問題を修正しました。
    ([UUM-159099](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159099))

- `UI Toolkit`: SVGサムネイルのレンダリングごとにグラフィックメモリが増加し、数千のSVGファイルのサムネイルを生成する際にメモリが枯渇する問題を修正しました。
    (UUM-162582)

- `UI Toolkit`: SVGのインポート時に、より具体的なCSSルールが異なるセレクタタイプを使用している場合、それよりも具体的なルールが適用され、rect\#idや.a.b.などの複合セレクタが無視される問題を修正しました。
    ([UUM-163436](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163436))

- `UI Toolkit`: SVG インポートにおいて、SVG 2 の href 属性で記述された参照が無視され、その結果、use 要素、画像、および継承されたグラデーションが何もレンダリングされない問題を修正しました。
    ([UUM-163393](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163393))

- `UI Toolkit`: SVG インポート時に、セレクタのないルールに続くスタイルルールが黙って削除されてしまう問題を修正しました。
    ([UUM-163441](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163441))

- `UI Toolkit`: `PopupMenuSimulator` が `ToolbarMenu` のメニューをインターセプトせず、テスト中にシミュレートされたメニューではなくネイティブのメニューが開いてしまう問題を修正しました。
    (UUM-130785)

- `URP`: ピクセルパーフェクトカメラが投影設定を上書きした際に表示されるカメラインスペクタのメッセージの誤字を修正しました。
    ([UUM-161661](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161661))

- `URP`: カメラがレンダーテクスチャにレンダリングされ、かつレンダースケールが 1 でない場合、Forward+ ポイントライトがタイル状のブロック内で欠落したり、切り取られたりする問題を修正しました。
    ([UUM-160869](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160869))

- `Video`: Windows 環境で、コンテナのクロップが設定された H.264 または H.265 クリップの場合、VideoClip.width および VideoClip.height がエンコード後のフルサイズを返すようになりました。 この動作は OS X と同様になりました。
    ([UUM-150233](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-150233))

- `Windows`: Narrator などの UI Automation クライアントが接続されている状態で、2 回目の終了要求が届いた際に Windows プレーヤーが終了時にクラッシュする問題を修正しました。
    ([UUM-159257](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159257))

- `Windows`: Smart App Control が有効な Windows 環境で、FreeImage.dll およびテクスチャ圧縮ライブラリにデジタル署名が含まれていなかったため、エディタが起動しない問題を修正しました。
    ([UUM-163633](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163633))

- `Windows`: ウィンドウモードのプレーヤーで、IME候補ウィンドウが入力中のテキストの上に表示されてしまう問題を修正しました。
    ([UUM-146439](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-146439))

- `Windows`: Windowsエディタに同梱されているソースジェネレータDLLにデジタル署名が行われていなかったため、スクリプトのコンパイル中にSmart App Controlによってブロックされていた問題を修正しました。
    ([UUM-163628](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163628))

- `XR`: 現在の「品質」設定でレンダリングパイプラインアセットが使用されているにもかかわらず、デフォルトの「グラフィックス」設定で何も設定されていない場合、シングルパスインスタンス化時に右目の UI ツールキットパネルが正しくレンダリングされない問題を修正しました。
    ([UUM-160570](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160570))




## 6000.3.31f1 におけるパッケージの変更点

## 更新されたパッケージ

- `com.unity.collab-proxy`: [2.14.0](https://docs.unity3d.com/Packages/com.unity.collab-proxy@2.14//changelog/CHANGELOG.html) から [2.15.0] へ(https://docs.unity3d.com/Packages/com.unity.collab-proxy@2.15//changelog/CHANGELOG.html)

- `com.unity.inputsystem`: [1.20.1](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20//changelog/CHANGELOG.html) から [1.20.2](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20//changelog/CHANGELOG.html) へ

- `com.unity.remote-config`: [4.2.5](https://docs.unity3d.com/Packages/com.unity.remote-config@4.2//changelog/CHANGELOG.html) から [4.3.0](https://docs.unity3d.com/Packages/com.unity.remote-config@4.3//changelog/CHANGELOG.html) へ

- `com.unity.services.authentication`: [3.9.0](https://docs.unity3d.com/Packages/com.unity.services.authentication@3.9//changelog/CHANGELOG.html) から [3.9.1](https://docs.unity3d.com/Packages/com.unity.services.authentication@3.9//changelog/CHANGELOG.html) へ

- `com.unity.services.core`: [1.19.0](https://docs.unity3d.com/Packages/com.unity.services.core@1.19//changelog/CHANGELOG.html) から [1.19.1](https://docs.unity3d.com/Packages/com.unity.services.core@1.19//changelog/CHANGELOG.html)

- `com.unity.services.friends`: [1.4.1](https://docs.unity3d.com/Packages/com.unity.services.friends@1.4//changelog/CHANGELOG.html) から [1.4.2](https://docs.unity3d.com/Packages/com.unity.services.friends@1.4//changelog/CHANGELOG.html) へ

- `com.unity.services.leaderboards`: [2.3.5](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.3//changelog/CHANGELOG.html) から [2.4.1](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.4//changelog/CHANGELOG.html) へ

- `com.unity.services.vivox`: [16.11.0](https://docs.unity3d.com/Packages/com.unity.services.vivox@16.11//changelog/CHANGELOG.html) から [16.13.0](https://docs.unity3d.com/Packages/com.unity.services.vivox@16.13//changelog/CHANGELOG.html) へ

- `com.unity.terrain-tools`: [5.3.3](https://docs.unity3d.com/Packages/com.unity.terrain-tools@5.3//changelog/CHANGELOG.html) から [5.3.4](https://docs.unity3d.com/Packages/com.unity.terrain-tools@5.3//changelog/CHANGELOG.html) へ

- `com.unity.services.deployment`: [1.8.0](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.8//changelog/CHANGELOG.html) から [1.8.1](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.8//changelog/CHANGELOG.html)

- `com.unity.services.tooling`: [1.4.1](https://docs.unity3d.com/Packages/com.unity.services.tooling@1.4//changelog/CHANGELOG.html) から [1.5.1](https://docs.unity3d.com/Packages/com.unity.services.tooling@1.5//changelog/CHANGELOG.html) へ

- `com.unity.addressables.android`: [1.1.1](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html) から [1.1.2](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html)

- `com.unity.microsoft.gdk.discovery`: [1.3.0](https://docs.unity3d.com/Packages/com.unity.microsoft.gdk.discovery@1.3//changelog/CHANGELOG.html) から [1.4.0](https://docs.unity3d.com/Packages/com.unity.microsoft.gdk.discovery@1.4//changelog/CHANGELOG.html) へ

- `com.unity.steamworks-api`: [1.0.0](https://docs.unity3d.com/Packages/com.unity.steamworks-api@1.0//changelog/CHANGELOG.html) から [1.1.0](https://docs.unity3d.com/Packages/com.unity.steamworks-api@1.1//changelog/CHANGELOG.html) へ

**追加されたパッケージ**

- [com.unity.pipeline@1.0.1](https://docs.unity3d.com/Packages/com.unity.pipeline@1.0//changelog/CHANGELOG.html)

- [com.unity.pipeline.samples@1.0.1](https://docs.unity3d.com/Packages/com.unity.pipeline.samples@1.0//changelog/CHANGELOG.html)