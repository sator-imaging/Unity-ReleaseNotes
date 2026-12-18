# Unity 6000.7.1f1 LTS
公開日時: 2026年12月17日(木) 13:32:51 GMT  
https://unity.com/releases/editor/whats-new/6000.7.1f1

# 既知の問題（ 6000.7.1f1

- バースト (Trunk): プレイモードに入ると、MPPM 仮想プレーヤーでバーストコンパイルが強制的に無効化される
    ([UUM-163863](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163863))

- `キャッシュサーバー`: Accelerator V2 の制限：現在、Accelerator V2 の使用は、Hub 経由でプロジェクトを起動するユーザーに限定されています。これにより、-batchmode でエディターを起動するユーザーや、Unity エディターの実行ファイルを直接起動するユーザーは対象外となります \(UUM-165903\)

- `コンテンツのビルド`: 「メッシュデータの最適化」が有効になっている場合、Addressables ビルドにおいて、マテリアルに必要なメッシュの頂点データが削除される
    ([UUM-167223](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-167223))

- `コンテンツディレクトリ`: プレイモードに入ると、ルートアセットがURPグローバル設定を参照しているコンテンツディレクトリが読み込まれ、クラッシュレポートなしでエディタが終了する
    ([UUM-166252](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-166252))

- `CoreCLR`: ModelImporter を使用して保存すると、アニメーションクリップのカスタムカーブが失われる。clipAnimations
    ([UUM-164737](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164737))

- `Metal`: [macOS] エディタウィンドウを最大化してから元に戻すと、メモリリークが発生する
    ([UUM-164727](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164727))

- `Mono`: API互換性レベルが.NET Frameworkに設定されている場合に、CS0433「ApplicationSettingsBaseが両方に存在する」というコンパイルエラーが発生する
    ([UUM-167274](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-167274))

- `uGUI Framework`: 6000.3向けに作成されたカスタムILayoutElementおよびLayoutGroupスクリプトが、6000.6以降へのアップグレード後にコンパイルに失敗する
    ([UUM-168088](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-168088))



# 6000.7.1f1 リリースノート

## 機能

- `2D`: 「Sprite Custom Lit」および「Sprite Unlit」グラフ向けに、シングルパス・インスタンス化されたXRを含む、画面上の位置で2Dライトテクスチャをサンプリングする「Sample Light Texture」ノードをShader Graphに追加しました。

- `エディタ`: `-skipSceneTemplateDialog` コマンドライン引数を追加しました。これにより、プロジェクトを初めて開く際にシーンテンプレートダイアログが表示されなくなります。

- `iOS`: ウィンドウモードのマルチタスク環境で、iPadアプリのウィンドウがリサイズ可能な最小サイズを設定するための「最小ウィンドウ幅」および「最小ウィンドウ高さ」のプレイヤー設定を追加しました。

- `パッケージマネージャー`: `sampleFor` マニフェストプロパティのサポートを追加しました。これにより、パッケージは、リストされているパッケージのサンプルであることを宣言できるようになります。

- `パッケージマネージャー`: アセットストアの非推奨バージョンの UPM パッケージが、パッケージマネージャーウィンドウからインストールできるようになりました。

- `パッケージマネージャー`: クローズドネットワーク上のユーザーも、署名なしで UPM パッケージをエクスポートできるようになりました。



## 改善点

- `2D`: 「カスタム物理アウトライン」モジュールの「アウトライン詳細」スライダーを改善し、スプライトのの「Pixels Per Unit」値において、それ以上の効果がない範囲を陰影で表示し、その範囲の開始位置にスナップするよう改良しました。また、詳細が保存されていないスプライトは、その値以上には開始されなくなりました。

- `Text`: テキストの色のみが変更される場合、および UI Toolkit がジョブワーカースレッド上でテキストを生成する場合の、Advanced Text Generator のパフォーマンスを改善しました。
    (UUM-163579)

- `UI Toolkit`: USS フィルターが、フィルター定義ではないアセットを参照している場合に、警告がログに記録されるようになりました。



## 変更点

- `Package Manager`: エディタのクラウド環境が「production」または「staging」以外の値に設定されている場合、Package Manager が「production」環境を使用するように変更されました。



## 修正

- `2D`: Light2Dのカスタムマテリアルへの変更が、ドメインの再読み込みやプレイモードへの移行を必要とせずに、そのマテリアルを使用しているライトに反映されるようになりました。
    ([UUM-152882](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-152882))

- `2D`: 2D Lightの「Light Type」を「Provider」から変更しても、`Light2DProvider.GetMesh`によって返されるメッシュが変更されたりクリアされたりしなくなりました。
    ([UUM-163191](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163191))

- `2D`: `SpriteRenderer.sprite` をセカンダリテクスチャを持たないスプライトに変更した際、スプライトが以前のスプライトの法線マップを引き継いでしまう問題を修正しました
    ([UUM-161252](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161252))

- `2D`: シーンが「Build Profiles」のシーンリストに含まれておらず、「未使用の2Dバリアントを削除」がオンになっている状態で、`BuildPipeline.BuildPlayer` でビルドされたプレイヤーにおいて、シーンが「ビルドプロファイル」のシーンリストに含まれておらず、「未使用の 2D バリアントを削除」がオンになっている場合に、2D ライトの影が表示されない問題を修正しました。
    ([UUM-160655](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160655))

- `2D`: 無効なコライダータイプを持つタイルを含むタイルマップで「やり直し」を実行した際に発生していたクラッシュを修正しました。
    ([UUM-162880](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162880))

- `2D`: 「カスタム物理アウトライン」モジュールでアウトラインの詳細度を高く設定した際、頂点数が少なく、スプライトの端から大きな隙間が生じる問題を修正しました。
    ([UUM-165082](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-165082))

- `2D`: HDRエミュレーションスケールが1を超える場合、Alpha Blendのオーバーラップ演算下で、Light2Dシェーダーグラフマテリアルを使用するフリーフォームおよびスプライトライトのレンダリングが暗くなりすぎる問題を修正しました。
    ([UUM-161407](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161407))

- `2D`: GridLayout.GetBoundsLocal、LocalToCell、LocalToCellInterpolated、および WorldToCell が、NaN または無限大の引数に対してアサーションをログに出していた問題を修正しました。 これらは現在、ArgumentException をスローするようになりました。
    ([UUM-165146](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-165146))

- `2D`: シングルパス・インスタンス化されたXRにおいて、スプライトマスクおよび2Dライトのレンダリングが片方の目のみに適用される問題を修正しました。これにより、マスクされたスプライトが消えたり、マスクされていないスプライトが描画されたり、もう一方の目でライトの配置がずれる現象が発生していました。
    (UUM-164015)

- `2D`: グリッドコライダータイプのタイルについて、グリッドセルサイズまたはタイルマップのタイルアンカーが変更された際に、タイルマップコライダーの2D形状が更新されない問題を修正しました。
    ([UUM-164715](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164715))

- `アクセシビリティ`: GameActivityエントリポイントとアクセシビリティモジュールを使用するAndroidアプリが、起動中にバックグラウンドに移行した際に応答しなくなる（ANR）問題を修正しました。
    ([UUM-162994](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162994))

- `Android`: FLAG_ACTIVITY_CLEAR_TASK を使用してアプリを再起動した際に Activity がクラッシュする問題を修正しました
    ([UUM-162658](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162658))

- `Android`: 「バックグラウンドで実行」が有効になっているリサイズ不可のアプリケーションにおいて、一部のデバイスでスリープ状態から復帰し、ポートレートモードでロックを解除した後も、ランドスケープモードのサイズが維持されてしまう問題を修正しました。
    (UUM-155088)

- `Android`: OpenGLES を使用中に、使用されていないセカンダリディスプレイへの表示を試みた際、Samsung Exynos 搭載デバイスでクラッシュする問題を修正しました。
    ([UUM-163428](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163428))

- `Animation`: `AnimationUtility.ConstrainToPolynomialCurve` が `null` の `AnimationCurve` とともに呼び出された際に発生していたクラッシュを修正しました。現在は `ArgumentNullException` をスローするようになっています。
    ([UUM-164861](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164861))

- `Animation`: PlayableGraphで使用されているモデルのアニメーションクリップを再インポートした後、削除した際にエディタがクラッシュする問題を修正しました。
    ([UUM-164354](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164354))

- `Animation`: 型が UnityEngine.Object ではない EditorCurveBinding に対して AnimationUtility.GetEditorCurveValueType、GetFloatValue、GetObjectReferenceValue、または GetDiscreteIntValue が呼び出された際に発生していたエディタのクラッシュを修正しました。
    ([UUM-164058](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164058))

- `アニメーション`: 以前のエディターでの操作状況によっては、変更されていないアセットのビルド間で、AnimatorController を含む AssetBundle の内容や CRC が異なる場合がある問題を修正しました。
    ([UUM-162601](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162601))

- `Animation`: オーバーライド層の「Weight」が 0.5 以下の場合、整数およびオブジェクト参照プロパティがシーン内の値にリセットされるのではなく、下位層の値を保持するように修正しました。 値にリセットされる問題を修正しました。
    ([UUM-161002](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161002))

- `アセットのインポート`: 「ライトマップ UV の生成」が有効な状態でモデルをインポートする際、Smart App Control などによって UV アンラッパーが起動できない場合に発生していたエディタのクラッシュを修正しました。
    ([UUM-164046](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164046))

- `アセットパイプライン`: アセットのインポート中に「ファイルの開くに失敗しました」ダイアログで [キャンセル] を選択した際に発生していたクラッシュを修正しました。
    ([UUM-160151](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160151))

- `アセットパイプライン`: プレハブを含む多数のアセットを再シリアル化する際、AssetDatabase.ForceReserializeAssets の処理が極端に遅くなる問題を修正しました。
    (UUM-125054)

- `アセットパイプライン`: AssetDatabase.SaveAssetIfDirty のドキュメントにおいて、AssetModificationProcessor.OnWillSaveAssets が呼び出されないという誤った記述があったため、修正しました。
    ([UUM-162863](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162863))

- `ビルドパイプライン`: プレイヤービルドにおいて、インスタンス化されたオブジェクトの Loadable 参照が常に null になってしまう問題を修正しました。
    (UUM-161162)

- `ビルドパイプライン`: ウィンドウが狭い場合に、「ビルド分析」ウィンドウの「アセット」タブのインスペクタとその「選択」ボタンが切り取られてしまう問題を修正しました。
    ([UUM-155301](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-155301))

- `Burst`: 決定論的モードにおける ILogB の Burst による誤コンパイルを修正
    (UUM-164461)

- `Burst`: スカラー比較イントリニクス `cmpgt`、 `cmpge`、`cmpngt`、`cmpnge`（`_ss` および `_sd` バリアント）が、マネージド実行時に誤った上位要素を返す問題を修正しました。
    ([UUM-161682](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161682))

- `Burst`: 可変シフト組み込み関数 `Avx2.sllv_epi64`、`srlv_epi64` および `srav_epi32`（256ビットのバリエーションを含む）が、シフトカウントが要素幅より大きいか、または最上位ビットがセットされている場合に、マネージド実行で誤った結果を返す問題を修正しました。
    ([UUM-161684](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161684))

- `Burst`: 入力がNaNまたは符号付きゼロの場合、マネージド実行において`Sse`および`Sse2`の`min`および`max`イントリニクが、ハードウェア命令とは異なる結果を返す問題を修正しました。
    ([UUM-161687](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161687))

- `Burst`: `Sse4_2` の明示的な長さを指定する文字列比較イントリニクス \(`cmpestrm`、`cmpestri` および `cmpestr*` フラグ付きバリエーション\) について、否定が要求され、長さが負であるかベクトルより大きい場合、または入力に有効なゼロ要素が含まれている場合に、マネージド実行で誤った結果が返される問題を修正しました。
    ([UUM-161686](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161686))

- `Burst`: マネージド実行において、`Avx.mm256_permute2f128_ps`、`mm256_permute2f128_pd`、 `mm256_permute2f128_si256`、および `Avx2.mm256_permute2x128_si256` において、制御値のゼロ設定ビットを無視していた問題を修正しました。これにより、ハードウェア命令ではゼロが返される場合でも、非ゼロのレーンが返されることがありました。
    ([UUM-161685](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161685))

- `Burst`: マネージド実行において、NaN、無限大、および「最も近い偶数への丸め」の入力に対して、`F16C.cvtph_ps` および `F16C.cvtps_ph` が誤った結果を返す問題を修正しました。
    ([UUM-161681](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161681))

- `Burst`: バイトシフトカウントが 16以上の場合に発生していた、`Ssse3.alignr_epi8` および `Avx2.mm256_alignr_epi8` の範囲外読み取りを修正しました。
    ([UUM-161683](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161683))

- `エディタ`: `EditorApplication.playModeStateChanged` コールバックで例外が発生した後、プレイモードでスクリプトが再コンパイルされる際に、「Mismatched state in DefaultScenario」というアサーションが記録される問題を修正しました。
    ([UUM-164137](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164137))

- `エディタ`: `EndStaticPreview()` が呼び出される前に `PreviewRenderUtility` がクリーンアップされた際に発生していたエディタのクラッシュを修正しました。
    ([UUM-158966](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158966))

- `エディタ`: ヒエラルキーウィンドウで「Create Empty Parent」を使用して作成された GameObject が、名前変更モードに入らない問題を修正しました。
    ([UUM-163850](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163850))

- `エディタ`: Mac でオーディオファイルを素早く複製した際に発生していたエラーを修正しました。
    ([UUM-147840](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-147840))

- `エディタ`: 検索フィルターが有効な状態で項目を選択した際、階層ウィンドウの内容が1フレーム分ずれる問題を修正しました。
    ([UUM-163845](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163845))

- `エディタ`: MSBuild コンパイルパイプラインが有効で、csc.rsp ファイルに -warnaserror+ が含まれている場合、Project Auditor がコンパイラ警告をエラーとして報告する問題を修正しました。
    (UUM-163174)

- `エディタ`: プロジェクト監査ツール：VisualEffectAssets に起因するメッシュの読み取り/書き込みに関する問題を報告するように修正しました。
    ([UUM-161609](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161609))

- `エディタ`: Windows: プレイモード時、特にカスタム UI スケーリングを使用している場合に、IME 候補ウィンドウがテキストカーソルから離れた位置に表示される問題を修正しました。
    ([UUM-162381](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162381))

- `エンジン診断`: 「診断データ収集」が有効な iOS ビルドプロファイルがアクティブな状態で、スクリプトからビルドされた tvOS および visionOS の Xcode プロジェクトにおいて、プライバシーマニフェスト内で診断データ型が宣言される問題を修正しました。
    (UUM-163761)

- `Entities`: 階層が深い場合にスタックオーバーフローが発生しないよう、`LocalToWorldSystem` で使用されるスタックの量を削減しました。
    (UUM-164217)

- `Entities Graphics`: D3D11 の Entities Graphics において、SparseUploader 内で `LockBufferForWrite Graphics Buffer` をマッピングする際のストールが原因で、GPU フレーム時間が長くなる問題を修正しました。 (UUM-160399)

- `GI`: ヌルなライトに対して `Lightmapping.SetLightDirty` を呼び出した際に発生するエディタのクラッシュを修正しました。
    ([UUM-163803](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163803))
    ([UUM-163803](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163803))

- `Graphics`: パーシステントパイプライン状態キャッシュのサイズ制限を制御するための `vulkan-pso-max-size-mb` 設定を boot.config に追加しました（\(0 = 無制限; Androidではデフォルトで50 MB、その他のプラットフォームでは無制限）。これにより、ドライバのパイプラインキャッシュが制限値を超えた場合、ログには単に「パイプラインキャッシュデータの取得に失敗しました」と表示されるだけでなく、キャッシュサイズ、制限値、および変更すべき設定が報告されるようになりました。
    ([UUM-159420](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159420))

- `Graphics`: ディスクリートGPUでのパフォーマンスを向上させるため、GPUスキニングの中間バッファがGPUメモリ内に確実に配置されるようにしました。
    ([UUM-132599](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-132599))

- `Graphics`: HDRPのReflectionProbeTextureCacheが一時的なRenderTextureをリークする問題を修正しました。一例として、キューブプローブがアトラスにアップロードされ、その後60フレーム間アイドル状態になるたびに、2つのRenderTextureオブジェクトがリークする現象があります \(E.g. レベル読み込みや、プレイ中のアトラスの更新時など）。
    ([UUM-164338](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164338))

- `Graphics`: HDRPのLocalVolumetricFogが、OnDestroyでテクスチャマテリアルを解放せず、破棄されない問題を修正
    ([UUM-164550](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164550))

- `Graphics`: デフォルト構築された ScriptableRenderContext に対して ScriptableRenderContext.Cull を呼び出した際に発生していたクラッシュを修正しました。エディタでは、代わりに InvalidOperationException がスローされるようになりました。
    ([UUM-163651](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163651))

- `Graphics`: Unity Graphics Kernel デバイス上でグラフィックスジョブを使用してレンダリングする際、スクラッチバッファで発生していたアサーション違反を修正しました。
    (UUM-162213)

- `Graphics`: レンダリングデバッガーで Mipmap ストリーミングのデバッグビューを有効にするとマテリアルが変更され、プロジェクトの保存時に不変のパッケージアセットが変更されたという警告が表示される問題を修正しました。
    ([UUM-161534](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161534))

- `Graphics`: `AttachmentDescriptor` のコンストラクタが、`target`、`loadExistingContents`、`storeResults`、および `resolve` パラメータを無視していた問題を修正しました。これはデフォルトコンストラクタの実装が欠落していたためです。既存のコードでは、ロード/ストアパラメータが正しく初期化されている可能性があります。
    ([UUM-163434](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163434))

- `Graphics`: Camera::StandaloneRenderToCubemap でのクラッシュを修正しました。これは、EditorCameraUtils.RenderToCubemap が null の Camera で呼び出された際に発生するクラッシュを修正しました。
    ([UUM-164738](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164738))

- `Graphics`: List および 0 より大きい Mesh LOD レベルを引数として呼び出した際に、Mesh.GetIndices が誤ったインデックスを返す問題を修正しました。
    (UUM-162480)

- `Graphics`: Vulkanのプリトランスフォームが有効な状態でデバイスを回転させた際に、URPで発生していたレンダリングアーティファクトを修正しました。レンダリンググラフは、アタッチメントが一致しないレンダリングパスを統合しなくなりました。
    ([UUM-157173](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-157173))

- `Graphics`: Vulkanネイティブプラグインが、パイプラインバリアなしではミップマップストリームされたテクスチャを維持できない問題を修正しました。AccessTextureByID を使用する際は、kUnityVulkanResourceAccess_MarkOnly を使用してください。
    (UUM-157492)

- `IMGUI`: 無効な EditorSkin 値を指定して EditorGUIUtility.GetBuiltinSkin を呼び出した際にエディタがクラッシュする問題を修正しました。現在は ArgumentOutOfRangeException がスローされます。
    ([UUM-164864](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164864))

- `入力システム`: アクションが有効化された直後に、アクションコールバックからそのアクションが無効化された際、NullReferenceException が発生したり、初期状態のチェックが行われなかったりしていた問題を修正しました。
    (UUM-111690)

- `入力システム`: カスタムプロセッサの インタラクション、または複合パラメータがushortまたはuintフィールドに適用された際に発生していたArgumentExceptionを修正しました。
    ([UUM-163006](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163006))

- `入力システム`: InputTestFixtureのteardown処理により、プロジェクト全体のアクションが未割り当てかつ無効化されたままになる問題を修正しました。これにより、フィクスチャがセットアップされる前にシーンでアクションが有効化されていた場合、最初のテスト以降に実行されるテストがテストデバイスからの入力を受け取れなくなることがありました。
    ([UUM-144337](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-144337))

- `入力システム`: `AxisComposite` の `minValue` および `maxValue` が 0 を中心としていない場合、フル作動時に 0.5 や Infinity といった誤った大きさが返される問題を修正しました。
    ([UUM-162991](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162991))

- `入力システム`: `InputAction.RemoveAllBindingOverrides` が、`InputActionMap.AddBinding\(path, action\)` で追加されたバインディングなど、ID によってアクションを参照するバインディングからオーバーライドを削除しない問題を修正しました。
    ([UUM-163426](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163426))

- `入力システム`: NormalizeProcessor を修正し、ゼロが min と max の中間点にない場合、そのゼロ値を 0 にマッピングするようにしました。
    ([UUM-163385](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163385))

- `入力システム`: macOS 上で有線 Xbox コントローラーのトリガー値が、1 回押す間に 1 から 0 へ数回ループしてしまう問題を修正しました。
    ([UUM-131559](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-131559))

- `入力システム`: 入力システムを使用している際、別の指がタッチスクリーン上を移動している間にタップを行っても、UI Toolkitのボタンが反応しない問題を修正しました。
    ([UUM-138638](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-138638))

- `入力システム`: macOS上のデバイスシミュレータで、大文字を入力した後に、UIツールキットのポインタイベントがShiftキーが押されていると報告してしまう問題を修正しました。
    ([UUM-156797](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-156797))

- `iOS`: iOS Xcode プロジェクトのプライバシーマニフェストにおいて、「診断データの収集」が有効な場合に、収集されるデータ型が宣言されていない問題を修正しました。
    (UUM-159168)

- `カーネル`: FixedString、UnsafeText、および NativeText に対する TrimEnd\(\) および Trim\(\) の呼び出しで、誤った文字が削除され、エディタがクラッシュする問題を修正しました。
    ([UUM-163119](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163119))

- `macOS`: エディタ: macOS エディタが -logFile オプションを指定してコンソールにログを出力する際、クラッシュのスタックトレースが表示されない問題を修正しました。
    (UUM-163704)

- `マルチプレイヤー`: マルチプレイヤープレイモードウィンドウの非推奨通知で、Unityの将来のバージョンではなく「Unity 7.1」が削除対象バージョンとして表示されていた問題を修正しました。
    (UUM-166144)

- `パッケージマネージャー`: 未公開バージョンなど、レジストリに存在しないパッケージバージョンをリクエストした後、30秒間パッケージ検索でバージョンが返されない問題を修正しました。

- `Physics`: Physics.ContactModifyEvent が、衝突の接触点の一部（すべてではない）を無視した場合に、一方向または二方向の摩擦でクラッシュする問題を修正しました。
    ([UUM-161320](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161320))

- `Physics 2D`: 頂点が破棄された後に「ChainGeometry」および「PhysicsComposer.CreateChainGeometry」によって返されるチェーンが、解放済みのメモリを読み取ってしまう問題を修正しました。コレクションチェックが有効になっている場合、これらは例外をスローするようになりました。
    (UUM-166129)

- `Physics 2D`: 「PhysicsDestructor.SliceResult」、「PhysicsDestructor.FragmentResult」、「PhysicsQuery.WorldMoverResult」 およびコールバックターゲットの結果が、「Dispose」の後に使用されたり、2回破棄されたりした際に、解放済みのメモリを読み取ってしまう問題を修正しました。ガベージコレクションチェックが有効な場合、これらは「ObjectDisposedException」をスローするようになりました。
    ([UUM-164844](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164844))

- `Physics 2D`: 半径に NaN を指定して「Physics2D.CircleCast」を呼び出した際のアサーションを修正しました。 2D 物理演算のクエリでは、NaN の引数、または距離以外の無限大の引数が指定された場合、警告をログに記録し、結果を返さなくなりました。
    ([UUM-161335](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-161335))

- `Physics 2D`: チェックボックスのオン/オフを切り替えたり、「すべて無効」または「すべて有効」をクリックした際に、レイヤー衝突マトリックスが元に戻し操作を記録しない問題を修正しました。
    ([UUM-164391](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164391))

- `Profiler`: 1つのサンプルに65535個を超える子要素があるフレームにおいて、ジョブプロファイラーがすべてのマーカーを表示しない問題を修正しました。
    (UUM-164032)

- `Profiler`: Profilerのサンプルメタデータ文字列に含まれる非ASCII文字が、`RawFrameDataView.GetSampleMetadataAsString`および`HierarchyFrameDataView.GetItemMetadata`によって文字化けして返される問題を修正しました。
    ([UUM-164110](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164110))

- `Profiler`: `ProfilerRecorder.StartNew` に null の統計名を引き数として渡した際に発生していた `NullReferenceException` を修正しました。
    ([UUM-164112](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164112))

- `Profiler`: 「Profiler Captures」リストで、開いているキャプチャのハイライトが、ホバー時のハイライトよりも幅が狭くなる問題を修正しました。
    ([UUM-133337](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-133337))

- `Profiler`: 再生モードに入った際に開始されたキャプチャの最初のフレームについて、Profilerのスクリーンショットタイムラインに2つのサムネイルが表示されることがある問題を修正しました。
    ([UUM-152559](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-152559))

- `シーンマネージャー`: `LoadSceneMode.Single` を使用してコンテンツディレクトリのシーンを読み込んだ際、未使用のアセットがアンロードされなかったため、シーン変更のたびにメモリが増加する問題を修正しました。
    (UUM-161067)

- `シーン/ゲームビュー`: Windows で韓国語 IME がハングルモードになっている状態で、テキストフィールドの編集中にシーンビューを右クリックすると、最初のキー入力が無視される問題を修正しました。これにより、プレイモード中のランタイム IMGUI テキストフィールドへの最初の文字入力に関する問題も修正されます。
    (UUM-147371)

- `スクリプティング`: 名前空間の上部と内部の両方で using エイリアスが宣言されていた場合、生成された AutoStaticsCleanup コードで発生していたコンパイルエラー \(CS1537\) を修正しました。
    ([UUM-164131](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164131))

- `Scripting`: `SerializableManagedRef::AssertKlassMeetsRequirements` における誤検知のアサートを修正しました。これは、MonoBehaviour が `[SerializeReference]` フィールドを保持しており、その具体的な型が親クラスから継承するのではなく、`[ExtensionOfNativeClass]` 属性を直接持っていた場合に、Playモードに入るとクラッシュを引き起こしていた誤検知のアサートを修正しました。
    (UUM-148726)

- `スクリプティング`: Awaitable が処理を完了している最中に、別のスレッドからその CancellationToken がキャンセルされた場合に発生する可能性のあるフリーズを修正しました。
    ([UUM-165325](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-165325))

- `Scripting`: ExecutionContext.SuppressFlow ブロック内で、キャンセル可能な CancellationToken を持つ Awaitable メソッドが呼び出された際に発生していた InvalidOperationException を修正しました。
    ([UUM-162760](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162760))

- `スクリプティング`: ワーカースレッド上のジョブで実行されるコードについて、コードカバレッジが「カバレッジなし」と報告される問題を修正しました。
    ([UUM-151173](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-151173))

- `Scripting`: スタックトレースの種類が「Script Only」に設定されている場合、開発用以外のプレーヤーでログに記録されるエラーのスタックトレースが空になる問題を修正しました。
    ([UUM-162758](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162758))

- `スクリプティング`: ApiUpdater によって更新された型参照を含むアセンブリにおいて、特定のシナリオで発生するアセンブリの破損を修正しました
    ([UUM-164419](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164419))

- `Serialization`: SerializeReference データの型が struct から class へ、またはその逆に変更されたオブジェクトに対して EditorJsonUtility.FromJsonOverwrite を使用すると、エディタがクラッシュする問題を修正しました。

- `Shadergraph`: HLSL関数から作成されたノードの入力値が、4つ未満のコンポーネントを持つ動的ベクトル、またはfloat1もしくはint1である場合、そのデフォルト値が無視される問題を修正しました。
    ([UUM-162814](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162814))

- `Shadergraph`: HLSL関数から作成されたノードのRange値およびDefault値が、ドイツ語やフランス語など、小数点区切りとしてコンマを使用する地域形式で誤って読み込まれる問題を修正しました。
    ([UUM-162813](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162813))

- `Shadergraph`: HLSL関数から作成されたノードの「Static」および「Referable」ヒントについて、関連するヒントが「sg:」プレフィックスなしで記述されていた場合に拒否される問題を修正しました。
    ([UUM-162812](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162812))

- `Shadergraph`: UI ToolkitのShader Graphで、再生モードに入った後にノードのプレビューが表示されなくなる問題を修正しました。
    ([UUM-163950](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163950))

- `Shaders`: クラッシュやタイムアウトの原因となるシェーダーバリアントの有効キーワードに関する追加情報が、コンソールログメッセージに追加されました。また、editor.log ファイルにも詳細情報が追加されました。

- `Shaders`: 組み込みの Standard シェーダーを使用する際、Shader Variant Collections からのシェーダーバリアントが、組み込みの Standard シェーダーを使用する際にビルドから誤って削除されてしまう問題を修正しました。
    ([UUM-146254](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-146254))

- `SRP Core`: URP プロジェクトの作成または開きの際に、macOS で「初期化されていない可能性のある変数の使用」というシェーダー警告が記録される問題を修正しました。
    ([UUM-157663](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-157663))

- `SRP Core`: NativeArray を縮小する際に ArrayExtensions.ResizeArray が ArgumentException をスローする問題を修正しました。
    ([UUM-159070](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159070))

- `SRP Core`: CoreMatrixUtils.MultiplyProjectionMatrix および MultiplyOrthoMatrix が、正射影行列に対して誤った最下行を返す問題、および MultiplyOrthoMatrix が centered が false の場合に中心化されたコードパスを使用してしまう問題を修正しました。
    ([UUM-163462](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163462))

- `SRP Core`: 割り当てられた範囲がすべて最大値より上、または最小値より下にある場合、FloatRangeParameter および NoInterpFloatRangeParameter が、最小値と最大値の範囲外（開始値が終了値より大きい）の値を格納してしまう問題を修正しました。
    ([UUM-158894](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158894))

- `SRP Core`: 両方の境界が 0 でない場合、TextureCurve のループ処理において、境界付近で誤った値が評価される問題を修正しました。
    ([UUM-158632](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158632))

- `SRP Core`: ObservableList.ItemAddedが、リストに既に存在する項目を追加する際、新しい項目のインデックスではなく、それより前の同一項目のインデックスを報告してしまう問題を修正しました。
    ([UUM-163095](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163095))

- `SRP Core`: レンダリングデバッガーのパネルやウィジェットが16個以上ある場合、同じ順序のものがランダムな順序で表示される問題を修正しました。
    ([UUM-163096](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163096))

- `SRP Core`: 屋根として使用される平面（Plane）などの片面ジオメトリにおいて、最初の数十フレームの間、サーフェスキャッシュによる間接照明が暗く、斑点状になる問題を修正しました。
    (UUM-163517)

- `SRP Core`: `AddKey` または `RemoveKey` を呼び出した後、`TextureCurve.length` が以前のキー数を返す問題を修正しました。
    ([UUM-162859](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162859))

- `SRP Core`: テクスチャが割り当てられているテクスチャパラメータのオーバーライド状態を切り替えても、VolumeComponent.GetStateHash が変更されない問題を修正しました。
    ([UUM-162811](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162811))

- `Text`: 「高度なテキストジェネレーター」を使用する際、タブを含むテキスト行が下にずれて高くなってしまう問題を修正しました。
    ([UUM-162298](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162298))

- `Text`: 「Advanced Text Generator」が `nobr` リッチテキストタグ内で単語を途中で分割してしまう問題を修正しました。これにより、テキストは CSS の `white-space: nowrapのように、テキストが1行に収まるようになりました。
    ([UUM-162975](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162975))

- `Text`: 値が指定されていない場合、Advanced Text Generator が mspace タグの duospace 属性を無視してしまう問題を修正しました。
    ([UUM-158349](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158349))

- `TextMeshPro`: フォーマット文字列と 2 つの整数引数を指定して TMP_Text.SetText を呼び出した際に発生していたコンパイラエラー \(CS0121\) を修正しました。
    ([UUM-158930](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158930))

- `TextMeshPro`: 複数行の入力フィールドで、行を削除した後もテキストの末尾を過ぎてスクロールしたままになる問題を修正しました。
    ([UUM-107498](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-107498))

- `TextMeshPro`: 組み込みフォントまたはパッケージフォントから生成された TextMeshPro フォントアセットを保存する際のエラーを修正しました。
    ([UUM-149516](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-149516))

- `TextMeshPro`: `<font>` タグが、同じテキスト内の前のタグで指定されたマテリアルでレンダリングされてしまう問題を修正しました。
    ([UUM-158406](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158406))

- `TextMeshPro`: サイズタグ内、またはサイズが指定されたテキストスタイル内の太字テキストについて、コンポーネントの「フォントサイズ」を増やすと文字間隔が広くなってしまう問題を修正しました。
    ([UUM-136998](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-136998))

- `TextMeshPro`: 「Advanced Text Generator」を使用しているテキストが、スクリプトによって行われたフォントアセットの「Spacing Offset」および「Tab Multiple」の変更を反映しない問題を修正しました。
    ([UUM-162121](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162121))

- `TextMeshPro`: インスペクターのコンテキストメニューから「リセット」を選択した後、TextMesh Pro の UI テキストが極端に小さくなってしまう問題を修正しました。
    ([UUM-130515](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-130515))

- `TextMeshPro`: Mono上で実行する際、8などの特定の幅 \(WD%\) 値に対して、TextMeshProの「自動サイズ調整」が適切なフォントサイズに設定されない問題を修正しました。
    ([UUM-131645](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-131645))

- `Timeline`: ミュートされているトラックのミュートボタンのツールチップに、「Unmute」ではなく「Umute」と表示される問題を修正しました。
    ([UUM-164142](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164142))

- `タイムライン`: 新しいクリップが追加されたり、既存のクリップの開始時刻が変更されたりした際に、開始時刻が同一のクリップの順序が入れ替わってしまう問題を修正しました。
    ([UUM-145582](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-145582))

- `uGUI`: 「子要素の強制展開」が有効になっている場合、または子要素のサイズが可変である場合に、水平および垂直のレイアウトグループが、レイアウト要素の最大幅または最大高さを超えて子要素を伸縮させてしまう問題を修正しました。
    ([UUM-147839](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-147839))

- `UI Toolkit`: ドメインの再読み込み後、UI ビューポートまたは階層から、切り取られた UI ドキュメント要素を貼り付けられない問題を修正しました。
    ([UUM-164363](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164363))

- `UI Toolkit`: `LocalizedString` バインディングなど、独自のプロパティドロワーを持つ型のバインディングを編集する際に発生していた `NullReferenceException` を修正しました。
    (UUM-160734)

- `UI Toolkit`: 別のクリップに切り替えた後も、UI Toolkit 要素が Player 内で以前の UI アニメーションクリップのアニメーション値を保持してしまう問題を修正しました。
    ([UUM-158090](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-158090))

- `UI Toolkit`: フィルターが適用された回転要素の子要素が Z 軸に沿って平行移動された際、ワールド空間のパネルが移動したりサイズ変更されたりする不具合を修正しました。
    ([UUM-163600](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163600))

- `UI Toolkit`: `justify-content: space-around が指定され、他の子要素が存在しない場合に、絶対位置指定された要素の位置情報が不正になる問題を修正しました。
    ([UUM-162866](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162866))

- `UI Toolkit`: オフセットを持たない絶対位置指定要素が、中央揃えまたは端揃えに設定された際、親要素のパディングやボーダー、および自身のマージンを無視してしまう問題を修正しました。

- `UI Toolkit`: USSルールが`transition-property`を、`length`のようなプロパティ名ではない値に設定した場合に、要素のスタイルが適用されないというArgumentNullExceptionが発生する問題を修正しました。 長さなどの値に設定された場合に、要素にスタイルが適用されないという `ArgumentNullException` が発生する問題を修正しました。
    ([UUM-163443](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163443))

- `UI Toolkit`: USSグリッドトラックでminmax\(\)を1つの引数で使用した場合、スタイル更新時に発生していたArgumentOutOfRangeExceptionを修正しました。インポーターは現在、この値に対して警告を表示します。
    ([UUM-163438](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163438))

- `UI Toolkit`: GenericDropdownMenu が開いている状態でパネルが破棄された際に例外が発生する問題を修正しました。
    (UUM-165123)

- `UI Toolkit`: ファイル ID なしで名前のみを指定して Filter Shader Graph を参照する USS フィルターが適用されない問題を修正しました。
    (UUM-163545)

- `UI Toolkit`: 行の高さが行の内容に依存する場合、DynamicHeight仮想化を使用するListView、 TreeView、MultiColumnListView、または MultiColumnTreeView で、行の高さが行の内容に依存する場合に、ターゲット項目が表示されない問題を修正しました。
    ([UUM-162969](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162969))

- `UI Toolkit`: 同じイベントに対する以前のコールバックによってコンポーネントが削除された場合、コンポーネントの`[RegisterCallback]` ハンドラ、またはその `[StyleProperty]` 同期によって `InvalidOperationException` がスローされる問題を修正しました。これは、同じイベントに対する以前のコールバックによってコンポーネントが削除された場合に発生していました。
    (UUM-162717)

- `UI Toolkit`: UXML Inspector のプレビューおよび UI Builder のキャンバスで、アラビア語の「ラム・アレフ」合字がレンダリングされない問題を修正しました。
    ([UUM-164006](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164006))

- `UI Toolkit`: AssetTableEntry がテーブルに再度追加された際、古いデータがキャッシュされたままになる問題を修正しました。
    ([UUM-162826](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162826))

- `UI Toolkit`: 線形グラデーションの角度単位のみが変更された場合（例：90deg から 0.25turn へ）、背景画像のトランジションが開始してしまう問題を修正しました。
    ([UUM-163673](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163673))

- `UI Toolkit`: `RegisterCallback` を通じて引数値を指定して登録されたコールバックが、`EventArg.Unregister` によって同じ要素から等しい値が削除された後にスキップされる問題を修正しました。

- `UI Toolkit`: `[OnComponentChanged]` メソッドと `[UxmlObjectReference]` フィールドを宣言した `[VisualElementComponent]` 構造体で発生していたコンパイルエラーを修正しました。
    (UUM-163936)

- `UI Toolkit`: UI Test Framework パッケージを使用するプロジェクトにおいて、RuntimeUITestFixture から発生していた CS0618 の廃止予定 API に関する警告を修正しました。
    (UUM-163958)

- `UI Toolkit`: テーマによってインポートされたスタイルシートを編集しても、再インポートされるまでパネルのスタイルが更新されない問題を修正しました。
    (UUM-160336)

- `UI Toolkit`: EventCallbackGroup.Unregister が、そのコールバックのいずれかが単独で登録されていた場合、または別の登録済みグループが同じコールバックで開始されていた場合に、誤ったコールバックを削除してしまう問題を修正しました。が削除される問題を修正しました。

- `UI Toolkit`: 値の単位のみが変更された場合（ （例：90deg から 0.25turn へ）という場合のみ、トランジションが開始される問題を修正しました。
    ([UUM-163622](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163622))

- `UI Toolkit`: USSで単位付きで作成されたフィルター値と、スクリプトから作成された同じ値を持つFilterParameterの間で、FilterParameterの等価性チェックがfalseを返す問題を修正しました。
    ([UUM-163621](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163621))

- `UI Toolkit`: `flex-wrap` を指定したフレックスコンテナにおいて、`column-gap` または `row-gap` のみに起因してオーバーフローするアイテムが折り返されない問題を修正しました。
    ([UUM-162869](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162869))

- `UI Toolkit`: コンテナの横軸方向のパディングやボーダーが不均一である場合、または子要素の横軸方向のマージンが不均一である場合に、`flex-wrap: wrap-reverse` が行を誤った側に配置する問題を修正しました。
    ([UUM-162867](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162867))

- `UI Toolkit`: SVG サムネイルのレンダリングごとにグラフィックメモリが増加し、数千個の SVG ファイルのサムネイルを生成する際にメモリが枯渇する問題を修正しました。
    (UUM-162582)

- `UI Toolkit`: `auto` を使用する、または `span` で始まる `grid-column` および `grid-row` の値（例: `span 2` / `span 4`）に関するインポート警告を修正しました。
    ([UUM-163903](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163903))

- `UI Toolkit`: 同一の要素に対して `RegisterCallback` を 2 回呼び出し、引数の型が異なる同じオブジェクトを渡した場合に発生していた `InvalidCastException` を修正しました。
    ([UUM-165347](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-165347))

- `UI Toolkit`: 正方形ではない要素において、線形グラデーションの背景が歪んだ角度で描画される問題を修正しました。
    ([UUM-160804](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-160804))

- `UI Toolkit`: Xcode 27 において、ローカライゼーションパッケージが原因で iOS プロジェクトが破損する問題を修正しました。2 で、Tests ターゲットの InfoPlist.strings グループをメイングループに追加したことで、iOS プロジェクトが動作しなくなる問題を修正しました。
    (UUM-164807)

- `UI Toolkit`: Swift Xcode プロジェクトタイプを使用する iOS プロジェクトをエクスポートする際、ローカライゼーションパッケージが例外をスローする問題を修正しました。
    (UUM-164828)

- `UI Toolkit`: ツールバーを削除して再度追加した後、新しく作成された TSS テーマファイルが UI Builder の「テーマ」ドロップダウンに表示されない問題を修正しました。
    ([UUM-164023](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164023))

- `UI Toolkit`: 曲面を持つワールド空間上の要素に対してポインタで選択を行う際、要素のエッジ上またはそのすぐ隣にレイが当たった場合に結果が不一致になる問題を修正しました。
    (UUM-163561)

- `UI Toolkit`: 要素の背景色が、ボーダーの半径よりも太いボーダーの角から1ピクセル分透けて見える問題を修正しました。
    ([UUM-159554](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159554))

- `UI Toolkit`: スタイルシートを再インポートした後、「スタイルシート」ウィンドウでスタイルシートのヘッダーが「&lt;null&gt;」と表示される問題を修正しました。
    (UUM-160335)

- `UI Toolkit`: 「Panel Settings Scale」が 2 に設定されている場合、`MeshGenerationContext.DrawText` で描画されたテキストが `Label` の半分のサイズになってしまう問題を修正しました。
    ([UUM-164240](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164240))

- `UI Toolkit`: フォーカスを失ったり再描画されたりした後、Advanced Text Generator を使用しているテキストフィールドで、カーソル位置、選択範囲、またはテキストが古いまま表示されることがある問題を修正しました。
    ([UUM-162431](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162431))

- `UI Toolkit`: 「高度なテキストジェネレータ」を使用する際、小数幅のテキストが、レイアウトボックスとは異なる行数でレンダリングされることがある問題を修正しました。
    (UUM-162742)

- `UI Toolkit`: UI Builder インスペクタの角度単位ドロップダウンに、「なし」および「初期」オプションが表示されていたが、これらを選択しても効果がなかった問題を修正しました。
    ([UUM-159103](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-159103))

- `UI Toolkit`: アイテムをリストの末尾にドラッグする際、ListViewのドラッグ用ホバーバーが、交互に表示される行の背景の背後に隠れてしまう問題を修正しました。
    ([UUM-163103](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163103))

- `UI Toolkit`: データソースの種類に多数のパスが含まれている場合、UI Builderの「データソースパス」フィールドにネストされたパスが表示されない問題を修正しました。
    ([UUM-163810](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163810))

- `UI Toolkit`: トラック数を 0 に設定した後、UI ビルダーの [テンプレート列] および [テンプレート行] リストに 1fr トラックが表示される問題を修正しました。
    ([UUM-162948](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162948))

- `UI Toolkit`: テキストで使用されているフォントファイルを再インポートした後、UI Toolkitのテキストが消え、「テキストを生成できません」というエラーが表示される問題を修正しました。
    ([UUM-162073](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162073))

- `UI Toolkit`: シーンの UI ドキュメントのドキュメント行が選択されている際に、UI ビューポートへの貼り付けが利用できない問題を修正しました。
    ([UUM-164360](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164360))

- `UI Toolkit`: UXMLのインポートエラーおよび警告がコンソールに表示される際、ソースアセットのパスが含まれていなかった問題を修正しました。
    ([UUM-165227](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-165227))

- `UI Toolkit`: 「UI Toolkit Samples」ウィンドウの Z-Index ページが狭いウィンドウ幅に対応するよう修正し、「Animated Z-Index」サンプルの重ね順を修正しました。
    (UUM-165124)

- `Unity Physics`: ボディのペアに複数の接触マニフォールドがある場合（例：2か所で接触する複合コライダー）、ダイレクトソルブされたボディが接触を失ったり、コライダーを飛び越えたり、コライダーを貫通したり、シミュレーションが再現できなくなる問題を修正しました。
    (UUM-162201)

- `URP`: プリファブインスタンスの子オブジェクト上のポストプロセスボリュームを変換する際に、レンダーパイプラインコンバーターが応答しなくなる問題を修正しました。この問題により、プロジェクトオーディターの「URP へ移行」の「修正」ボタンが「コンバーターの実行中」の状態から抜け出せなくなっていました。
    ([UUM-163940](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163940))

- `URP`: レンダリングデバッガーの「オーバードローモード」設定のツールチップの文法上の誤りを修正しました。
    ([UUM-164455](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-164455))

- `VFX Graph`: 「アセット」>「作成」>「ビジュアルエフェクト」> 「ビジュアルエフェクトのデフォルト」が、既存の「ビジュアルエフェクトのデフォルト」アセットを無警告で上書きしてしまう問題を修正しました。新しいアセットは、選択したフォルダ内に一意の名前で作成されるようになりました。
    ([UUM-163412](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163412))

- `VFX Graph`: ブラックボードのプロパティの編集内容が、元に戻すことはできるものの、やり直すことができない場合があった問題を修正しました。
    ([UUM-162215](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-162215))

- `Video`: VideoClip.width および VideoClip.height は、Windows 上でコンテナクロップが適用された H.264 または H.265 クリップの場合、完全なエンコードサイズを返すようになりました。この動作は OSX と統一されました。
    ([UUM-150233](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-150233))

- `Windows`: Smart App Controlが有効なWindows環境で、FreeImage.dllおよびテクスチャ圧縮ライブラリにデジタル署名が含まれていなかったため、エディタが起動しない問題を修正しました。
    ([UUM-163633](https://issuetracker.unity.com/api/v1.0/redirects/guid/UUM-163633))




## 6000.7.1f1 におけるパッケージの変更点

## 更新されたパッケージ

- `com.unity.ide.rider`: [3.0.38](https://docs.unity3d.com/Packages/com.unity.ide.rider@3.0//changelog/CHANGELOG.html) から [3.1.2](https://docs.unity3d.com/Packages/com.unity.ide.rider@3.1//changelog/CHANGELOG.html) へ

- `com.unity.services.authentication`: [3.9.0](https://docs.unity3d.com/Packages/com.unity.services.authentication@3.9//changelog/CHANGELOG.html) から [3.9.1](https://docs.unity3d.com/Packages/com.unity.services.authentication@3.9//changelog/CHANGELOG.html)

- `com.unity.services.leaderboards`: [2.3.5](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.3//changelog/CHANGELOG.html) から [2.4.1](https://docs.unity3d.com/Packages/com.unity.services.leaderboards@2.4//changelog/CHANGELOG.html)

- `com.unity.services.wire`: [1.7.0](https://docs.unity3d.com/Packages/com.unity.services.wire@1.7//changelog/CHANGELOG.html) から [1.7.1](https://docs.unity3d.com/Packages/com.unity.services.wire@1.7//changelog/CHANGELOG.html) へ

- `com.unity.services.deployment`: [1.8.0](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.8//changelog/CHANGELOG.html) から [1.8.1](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.8//changelog/CHANGELOG.html)

- `com.unity.services.tooling`: [1.4.1](https://docs.unity3d.com/Packages/com.unity.services.tooling@1.4//changelog/CHANGELOG.html) から [1.5.1](https://docs.unity3d.com/Packages/com.unity.services.tooling@1.5//changelog/CHANGELOG.html) へ

- `com.unity.addressables.android`: [1.1.1](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html) から [1.1.2](https://docs.unity3d.com/Packages/com.unity.addressables.android@1.1//changelog/CHANGELOG.html) へ

- `com.unity.services.levelplay`: [9.5.0](https://docs.unity3d.com/Packages/com.unity.services.levelplay@9.5//changelog/CHANGELOG.html) から [9.7.0](https://docs.unity3d.com/Packages/com.unity.services.levelplay@9.7//changelog/CHANGELOG.html)

- `com.unity.services.multiplayer`: [2.4.1](https://docs.unity3d.com/Packages/com.unity.services.multiplayer@2.4//changelog/CHANGELOG.html) から [2.5.1](https://docs.unity3d.com/Packages/com.unity.services.multiplayer@2.5//changelog/CHANGELOG.html) へ

**追加されたパッケージ**

- [com.unity.ui.figma@1.0.0](https://docs.unity3d.com/Packages/com.unity.ui.figma@1.0//changelog/CHANGELOG.html)