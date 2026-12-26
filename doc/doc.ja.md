# demo-swift-moneybook - ドキュメント

最終更新：2026-12-26

> [README](./README.ja.md) に戻る

## 必要なもの

- macOS と Xcode 14.3 以降（プロジェクトの設定は `LastUpgradeCheck = 1430`。iOS 16.4 SDK が必要）
- Swift 5（`SWIFT_VERSION = 5.0`）
- iOS 16.4 以降のシミュレータまたは実機（`IPHONEOS_DEPLOYMENT_TARGET = 16.4`、iPhone と iPad）
- サードパーティの依存なし（Swift Package Manager も CocoaPods も不使用）

## インストール

### ソースから Xcode で実行

```bash
git clone https://github.com/pardnio/demo-swift-moneybook.git
cd demo-swift-moneybook
open Moneybook.xcodeproj
```

Xcode で `Moneybook` ターゲットと iOS 16.4 以降のシミュレータを選び、Run（`⌘R`）を押します。

### コマンドラインでビルド（シミュレータ）

```bash
git clone https://github.com/pardnio/demo-swift-moneybook.git
cd demo-swift-moneybook
xcodebuild -project Moneybook.xcodeproj -target Moneybook -sdk iphonesimulator build
```

### 実機にインストール

このプロジェクトは自動署名（`CODE_SIGN_STYLE = Automatic`）を使い、元の作者の `DEVELOPMENT_TEAM` と Bundle Identifier `Pardn-Ltd.Moneybook` に結び付いています。自分のデバイスにインストールする前に、Xcode の Signing & Capabilities で自分のチームと一意の Bundle Identifier に変更してください。

## 使い方

### 画面

| | | | |
| - | - | - | - |
| ![ホーム](../image/home.png) | ![カレンダー](../image/date.png) | ![月の選択](../image/month.png) | ![追加](../image/income.png) |
| ![追加](../image/cost.png) | ![ドロワー](../image/tab.png) |  |  |

### 基本

このプロジェクトはインターフェースとサンプルデータだけを含みます。アプリを起動するとホーム画面が開きます。

| 操作 | 結果 |
|--------|--------|
| ナビゲーションのタイトル（`yyyy年MM月`）をタップ | ぼかしの月選択パネルを開閉し、タイトルの矢印を 180 度回転 |
| 月選択パネルのヘッダーの矢印をタップ | 年を -1 / +1 |
| 左上の `list.bullet` をタップ | 左からプロフィールのドロワーが滑り込む。戻るボタンで閉じる |
| 右上の `calendar` をタップ | 今月のカレンダーと記録の一覧をモーダルで表示 |
| 下部の `+` ボタンをタップ | 追加画面（カテゴリのグリッドとキーパッド）をモーダルで表示 |

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
