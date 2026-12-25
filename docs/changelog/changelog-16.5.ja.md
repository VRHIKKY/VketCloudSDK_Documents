# SDKマニュアル変更履歴 - Ver 16.5

## 2026年12月25日更新

## 2026年12月25日 - 追加されたページ

- リリースノート
    - [v16.7](../releasenote/releasenote-16.7.ja.md)
        - v16.7.3のリリースノートを追加

## 2026年11月13日更新

## 2026年11月13日 - 追加されたページ

- SDKツール
    - [シーンのインポート (Import Scene)](../SDKTools/ImportScene.ja.md)
        - シーンのインポートのページを作成

## 2026年10月9日更新

## 2026年10月9日 - 編集されたページ

- 動作環境
    - [動作環境](../AboutVketCloudSDK/OperatingEnvironment.ja.md)
        - 推奨PC環境をWindows 11、macOS 15.7以降に更新
        - ワールドに入室する端末スペックの記載を、[Vket Cloudワールドの遊び方](https://cloud.vket.com/howtoplay){target=_blank}の推奨環境を確認する案内に変更
- その他
    - [HS Dictionary](../HSDictionaryPage.ja.md)
        - 関連記事として、早引き辞典noteへのリンクを追加
    - 各ページに「Copy to LLM」ボタンを追加しました。ページ本文を Markdown としてコピーしたり、LLM に渡したりできます。

## 2026年9月16日更新

## 2026年9月16日 - 編集されたページ

- リリースノート
    - [v16.5](../releasenote/releasenote-16.5.ja.md)
        - v16.5.9のリリースノートを追加

## 2026年6月5日更新

## 2026年6月5日 - 編集されたページ

- リリースノート
    - [v16.5](../releasenote/releasenote-16.5.ja.md)
        - v16.5.8のリリースノートを追加

## 2026年6月5日 - 追加されたページ

- その他
    - [HS Dictionary](../HSDictionaryPage.ja.md): HeliScript API リファレンス辞書 (HS Dictionary) を公開しました。

## 2026年4月15日更新

## 2026年4月15日 - 追加されたページ

- リリースノート
    - [v16.6](../releasenote/releasenote-16.6.ja.md)
        - HeliodorLib Ver 16.6.0のリリースノートを追加

## 2026年4月10日更新

## 2026年4月10日 - 追加されたページ

- HCSLマニュアル
    - [HCSLリファレンス](../hcsl/hcsl_overview.ja.md)および配下のドキュメント一式を追加しました。

## 2026年3月27日更新

## 2026年3月27日 - 追加されたページ

- リリースノート
    - [v16.5](../releasenote/releasenote-16.5.ja.md)
        - v16.5.0のリリースノートの新しいページを追加
        - メイン機能: マイアセット/Activityインポート機能、ワールドプロファイラー、Unity 6対応
        - 新機能22件: VKC各種コンポーネントの機能追加・改善
        - 不具合修正21件: 各種バグフィックス
- ワールド制作の基本
    - [ワールドプロファイラー](../FirstStep/WorldProfiler.ja.md): ワールドプロファイラーに関する説明を追加しました。
- ワールド制作ガイド
    - [カスタムシェーダー(HCSL)](../WorldMakingGuide/CustomShader.ja.md): カスタムシェーダー(HCSL)に関する説明を追加しました。
- VKCComponents
    - [VKC Item PointLight](../VKCComponents/VKCItemPointLight.ja.md): VKC Item PointLightを追加しました。

## 2026年3月27日 - 編集されたページ

- VketCloudSettings
    - [RenderingSettings](../VketCloudSettings/RenderingSettings.ja.md): `Ambient Color`パラメータを追加しました。
- VKCコンポーネント
    - [VKC Item AreaCollider](https://vrhikky.github.io/VketCloudSDK_Documents/latest/VKCComponents/VKCItemAreaCollider.html)
    - [VKC Item Activity](https://vrhikky.github.io/VketCloudSDK_Documents/latest/VKCComponents/VKCItemActivity.html)
    - [VKC Item Audio](https://vrhikky.github.io/VketCloudSDK_Documents/latest/VKCComponents/VKCItemAudio.html)
    - [VKC Item BackgroundTexture](https://vrhikky.github.io/VketCloudSDK_Documents/latest/VKCComponents/VKCItemBackgroundTexture.html)
    - [VKC Item Camera](https://vrhikky.github.io/VketCloudSDK_Documents/latest/VKCComponents/VKCItemCamera.html)
    - [VKC Item Field](https://vrhikky.github.io/VketCloudSDK_Documents/latest/VKCComponents/VKCItemField.html)
    - [VKC Item Object](https://vrhikky.github.io/VketCloudSDK_Documents/latest/VKCComponents/VKCItemObject.html)
    - [VKC Item Particle](https://vrhikky.github.io/VketCloudSDK_Documents/latest/VKCComponents/VKCItemParticle.html)
    - [VKC Item Plane](https://vrhikky.github.io/VketCloudSDK_Documents/latest/VKCComponents/VKCItemPlane.html)
    - [VKC Item Spot](https://vrhikky.github.io/VketCloudSDK_Documents/latest/VKCComponents/VKCItemSpot.html)
    - [VKC Item TextPlane](https://vrhikky.github.io/VketCloudSDK_Documents/latest/VKCComponents/VKCItemTextPlane.html)
    - [VKC Item ](https://vrhikky.github.io/VketCloudSDK_Documents/latest/VKCComponents/VKCItem.html)
    - [VKC Item ](https://vrhikky.github.io/VketCloudSDK_Documents/latest/VKCComponents/VKCItem.html)
    - [VKC Item ](https://vrhikky.github.io/VketCloudSDK_Documents/latest/VKCComponents/VKCItem.html)
        - 「動的ローディング」と「自動ローディング」の概念を分けて、前者は「"AutoLoading":falseでゲーム中にLoad()実行」、後者を「"AutoLoading":true」としました。
    - [VKC Item Field](../VKCComponents/VKCItemField.ja.md): `Draco Quantization` (Draco圧縮), `Shadow Only`, `Occlusion Mask`を追加しました。
    - [VKC Item Object](../VKCComponents/VKCItemObject.ja.md): `Shadow Only`, `Occlusion Mask`を追加しました。
    - [VKC Attribute Action Trigger](../VKCComponents/VKCAttributeActionTrigger.ja.md): クリック検出の際にVKC Node Colliderが必要な旨を追記しました。
