最終更新：2026-12-26

> [!NOTE]
> この README は [SKILL](https://github.com/agenvoy/skill-readme-generate) によって生成されました。

***

<p align="center">
<strong>BUILD A WHOLE UIKIT BOOKKEEPING APP IN CHAINS!</strong>
</p>

<p align="center">
<a href="../LICENSE"><img src="https://img.shields.io/github/license/pardnio/demo-swift-moneybook?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README.ko.md">한국어</a> · <a href="https://demo-swift-moneybook.pardn.io/ja/">ドキュメント</a>
</p>

***

> チェーン式のビュー拡張、アニメーション付きの支出円グラフ、電卓風の入力キーパッドを備えた Swift UIKit 家計簿アプリのサンプル

## 目次

- [機能](#機能)
- [アーキテクチャ](#アーキテクチャ)
- [ライセンス](#ライセンス)
- [Author](#author)

## 機能

> `git clone https://github.com/pardnio/demo-swift-moneybook.git` · [ドキュメント](./doc.ja.md)

- **チェーン式の UIKit 拡張** — 同梱の PPDExtension では、すべての設定メソッドと Auto Layout の制約が自身を返すため、Storyboard のレイアウトなしで、各画面をコードだけで組み立てられます。
- **アニメーション付きの割合グラフ** — マスクした 2 つの半円を UIViewPropertyAnimator で順に回転させて割合を描きます。Core Graphics の描画も外部のグラフライブラリも使いません。
- **上から開く月の選択** — ナビゲーションのタイトルをタップすると矢印が回転し、12 か月のグリッドと年の切り替えを備えたぼかしのパネルが下りてきます。
- **自動で並ぶ月間カレンダー** — 初日の曜日、前月の末尾、週の余りを実行時に計算してグリッドを作り、今日を強調表示します。
- **電卓風の入力** — SF Symbols で並べた収入カテゴリの下に、日付の切り替え、説明欄、演算キーを備えたキーパッドを配置しています。

## アーキテクチャ

> [アーキテクチャの詳細](./architecture.ja.md)

```mermaid
graph TB
    Scene[SceneDelegate] --> Nav[UINavigationController]
    Nav --> Home[homeViewController]
    Home --> Pie[homePieView]
    Home --> Month[月の選択]
    Home --> Drawer[ドロワー tabLeftView]
    Home -->|present| Calendar[calendarViewcontroller]
    Home -->|present| Add[addViewController]
    Add --> NumPad[numPadView]
    Ext[PPDExtension] -.-> Home
    Ext -.-> Add
```

## ライセンス

このプロジェクトは [GPL-3.0 LICENSE](../LICENSE) で公開しています。

## Author

Just [open an issue](https://github.com/pardnio/demo-swift-moneybook/issues/new) to share an idea.

<a href="https://github.com/pardnio/demo-swift-moneybook/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/demo-swift-moneybook&cache_bust=2026-12-26" alt="demo-swift-moneybook contributors" />
</a>

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
