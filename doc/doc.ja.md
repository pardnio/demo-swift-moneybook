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

起動時に `SceneDelegate` がコードでウインドウを作り、`UINavigationController` に包んだ `homeViewController` をルート画面に設定します。

| 操作 | 結果 |
|--------|--------|
| ナビゲーションのタイトル（`yyyy年MM月`）をタップ | ぼかしの月選択パネルを開閉し、タイトルの矢印を 180 度回転 |
| 月選択パネルのヘッダーの矢印をタップ | 年を -1 / +1 |
| 左上の `list.bullet` をタップ | 左からプロフィールのドロワーが滑り込む。戻るボタンで閉じる |
| 右上の `calendar` をタップ | 今月のカレンダーと記録の一覧をモーダルで表示 |
| 下部の `+` ボタンをタップ | 追加画面（カテゴリのグリッドとキーパッド）をモーダルで表示 |

### 応用：サンプルデータを変更する

ホーム画面の日ごとの記録は、`Moneybook/view/homeViewController.swift` のトップレベルにあるグローバル配列 `datas` から読み込みます。この配列を書き換えると、ホームの内容を置き換えられます。例：

```swift
import UIKit

var datas: [[String:Any]] = [
	[
		"date": "2023/05/04 星期四",
		"total": -579,
		"list": [
			[
				"title": "午餐",
				"price": 120
			] as [String : Any],
			[
				"title": "交通",
				"price": 459
			] as [String : Any]
		]
	]
];
```

`cellForItemAt` は各フィールドを `as? String` / `as? Int` で読み取ります。型が違うフィールドは飛ばされ、ラベルは既定のテキストのままになります。`list` の中に `title` または `price` がない項目があると、その日の残りの項目は表示されません。

### 応用：円グラフの割合を調整する

`homeViewController.viewDidLoad()` は固定値で円グラフを作成します。

```swift
let homePieView = homePieView(70);
```

引数は 0〜100 の割合で、角度に変換されます。右の半円が 1.2 秒でその角度（最大 180 度）まで回転し、約 1.25 秒後に左の半円が 180 度を超える分を 0.4 秒で回転します。

### 応用：PPDExtension でビューを組み立てる

どの画面も PPDExtension のチェーン式メソッドを使っています。例として、`UIViewController` に中央揃えの丸いボタンを追加します。

```swift
import UIKit

class sampleViewController: UIViewController {

	override func viewDidLoad() {
		super.viewDidLoad();

		let button = UIButton()
			.img(UIImage(sys: "plus"))
			.text(color: .white, align: .center)
			.bg(color: UIColor(hex: "F97473"))
			.border(color: .black, width: 2)
			.radius(30)
			.touch(down: self, #selector(tap));

		_=view.child([button]);

		_=button
			.Xeq(X: view)
			.Beq(B: view, -30)
			.Weq(60)
			.Heq(60);
	};

	@objc func tap() {
		self.present(addViewController(), animated: true);
	};
};
```

`UIImage(sys:)` は failable initializer です。SF Symbol が見つからない場合、`UIButton.img(_:)` は `_image`（`folder.badge.questionmark`）を代わりに使います。

## 設定リファレンス

### ビルド設定

| 設定 | 値 |
|---------|-------|
| ターゲット | `Moneybook` |
| Bundle Identifier | `Pardn-Ltd.Moneybook` |
| Deployment Target | iOS 16.4 |
| デバイス | iPhone、iPad（`TARGETED_DEVICE_FAMILY = "1,2"`） |
| バージョン | `MARKETING_VERSION = 1.0`, `CURRENT_PROJECT_VERSION = 1` |
| 複数シーン | 無効（`UIApplicationSupportsMultipleScenes = false`） |

### 画面とコンポーネント

| ファイル | クラス | 役割 |
|------|-------|----------------|
| `view/homeViewController.swift` | `homeViewController` | ホーム：円グラフ、日ごとの記録、月の選択、ナビゲーションバーのボタン |
| `view/home/homePieView.swift` | `homePieView` | 月の支出 / 収入のラベルと、アニメーション付きの割合の円グラフ |
| `view/home/homeCollectViewCell.swift` | `homeCollectViewCell` | 1 日分のカード（日付のヘッダーと合計） |
| `view/home/homeDayRowView.swift` | `homeDayRowView` | 記録の行（タイトルと金額。2 行目以降は区切り線付き） |
| `view/home/monthCollectViewCell.swift` | `monthCollectViewCell` | 月ボタンのセル |
| `view/home/monthCollectViewHeader.swift` | `monthCollectViewHeader` | 前年 / 翌年を切り替える年のヘッダー |
| `view/home/tabLeftView.swift` | `tabLeftView` | 左のドロワー：アバター、名前、メールボタン、SNS ボタン |
| `view/calendarViewcontroller.swift` | `calendarViewcontroller` | 今月のカレンダーグリッドと記録の表 |
| `view/calendar/calendarCollectionViewCell.swift` | `calendarCollectionViewCell` | 日付のセル |
| `view/calendar/dataTableViewCell.swift` | `dataTableViewCell` | 記録の行（時刻、タイトル、金額） |
| `view/addViewController.swift` | `addViewController` | 追加画面：収入 / 支出の切り替え、カテゴリのグリッド、キーパッド |
| `view/add/addCollectionViiewCell.swift` | `addCollectionViewCell` | カテゴリボタンのセル |
| `view/add/numPadView.swift` | `numPadView` | 日付バー、説明欄、数字と演算子のキー、Enter キー |

### ホームのデータ構造（`datas`）

| キー | 型 | 用途 |
|-----|------|---------|
| `date` | `String` | 1 日分のカードのヘッダーのテキスト |
| `total` | `Int` | カードの右側の合計。サンプルデータは `price` キーを使うため、合計は既定のテキスト `-1234` のまま |
| `list` | `[[String:Any]]` | その日の記録。それぞれ `title: String` と `price: Int` を持つ |

### 追加画面のカテゴリ

| リスト | 項目 |
|------|-------|
| `incomeTypes`（表示中） | 薪水, 獎金, 回饋, 交易, 股票, 租金, 投資, 其他, 新增 |
| `costTypes`（定義のみで未接続） | 娛樂, 日用品, 房租, 醫療, 社交, 禮物, 3C, 其他, 自訂1–3, 新增 |

### カラーパレット

| Hex | 用途 |
|-----|-------|
| `#F97473` | メイン：追加ボタン、選択状態、今日、Enter キー、金額 |
| `#FCC852` | サブ：円グラフの下地、セグメントの選択、キーパッドの背景、ドロワー上部の背景 |
| `#47B7DF` | 演算子キー、メールボタン |

### PPDExtension のメソッド

| 対象 | メソッド | 説明 |
|---------|---------|-------------|
| グローバル | `vw`, `vh`, `safeTop()`, `safeBottom()` | 画面の幅と高さ、現在の key window のセーフエリア |
| `NSObject` | `_ { }` | 自身に対して設定用のクロージャを実行し、自身を返す |
| `UIView` | `init(_:_:_:_:)`, `frame`, `x`, `y`, `alpha`, `radius`, `radius(_:corner:)`, `clip(view:)`, `bg(color:)`, `bg(image:)`, `shadow()`, `border(color:width:)`, `border(vert:width:)`, `child(_:)`, `layer(_:)`, `rotate(angle:)` | 外観、サブビュー、レイヤー、回転 |
| `UIView`（Auto Layout） | `Teq`, `Beq`, `Leq`, `Req`, `Xeq`, `Weq`, `Heq` | アンカーの制約を作成して有効にし、`translatesAutoresizingMaskIntoConstraints` をオフにする |
| `UIStackView` | `init(axis:align:fill:gap:)`, `padding(T:/L:/B:/R:)`, `child(_:)`, `child(unsort:)`, `child(_:_:)`, `rm(_:)` | 軸、整列、分布、arranged subview |
| `UIButton` | `text`, `font`, `subFont`, `img`, `bg(image:mode:)`, `padding(L:/R:)`, `if(button:_:)`, `touch(down:_:)` | `UIButton.Configuration` に基づくタイトル、画像、イベント |
| `UILabel` | `text(_:color:align:row:wrap:)`, `font(weight:size:)`, `attr(txt:/clr:/size:weight:/charSpacing:/offset:/align:/minH:)` | 通常のテキストと装飾テキスト |
| `UICollectionView` | `init(_:_:_:_:_:)`, `proto(_:_:)`, `cell(_:_:)`, `cell(reuse:_:)`, `header(_:_:)`, `padding(vert:/horz:/T:/B:)` | デリゲート、登録、content inset |
| `UIVisualEffectView` | `init(style:)` | `UIBlurEffect.Style` からぼかしのビューを作成 |
| `UIColor` | `init(hex:)`, `init(rgb:)` | `RGB` / `RRGGBB` / `RRGGBBAA` の 16 進数と `"r/g/b/a"` 形式の文字列 |
| `UIImage` | `init?(sys:)`, `init?(name:)` | SF Symbols とアセットの画像 |
| `Date` | `startOfMonth`, `endOfMonth`, `endOfPreMonth`, `preMonth`, `nextMonth` | カレンダーで使う月の境界 |

### 現在の制限

このプロジェクトは UI の実装例です。

- データはすべてコードに書かれたサンプルで、保存機能はありません
- キーパッド、カテゴリボタン、ドロワーのボタン、カレンダーの日付、月ボタンには処理が割り当てられていません
- 追加画面の収入 / 支出の切り替えは、カテゴリの一覧を変更しません
- 月の選択では常に 5 月が強調され、円グラフの割合は 70% に固定されています

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
