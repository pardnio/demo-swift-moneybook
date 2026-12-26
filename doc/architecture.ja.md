# demo-swift-moneybook - アーキテクチャ

最終更新：2026-12-26

> [README](./README.ja.md) に戻る

## 概要

```mermaid
graph TB
    App[AppDelegate] --> Scene[SceneDelegate]
    Scene --> Nav[UINavigationController]
    Nav --> Home[homeViewController]
    Home --> Pie[homePieView]
    Home --> Days[日ごとの記録 CollectionView]
    Home --> Month[月の選択]
    Home -->|navigationController.view に追加| Drawer[ドロワー tabLeftView]
    Home -->|present| Calendar[calendarViewcontroller]
    Home -->|present| Add[addViewController]
    Data[(グローバルなサンプルデータ datas)] --> Days
    Ext[PPDExtension] -.-> Home
    Ext -.-> Calendar
    Ext -.-> Add
```

## Module: 起動

`AppDelegate` が既定のシーン設定を返し、`SceneDelegate` がコードでウインドウとナビゲーションスタックを作ります。

```mermaid
graph TB
    subgraph 起動
        A[AppDelegate @main] --> B[UISceneConfiguration Default Configuration]
        B --> C[SceneDelegate.scene willConnectTo]
        C --> D[UIWindow windowScene]
        D --> E[UINavigationController]
        E --> F[homeViewController]
    end
    Plist[Info.plist のシーン設定] --> B
```

## Module: homeViewController

ホーム画面は、スクロールコンテナ、ぼかしの月選択パネル、下部の追加ボタンで構成されます。

```mermaid
graph TB
    subgraph homeViewController
        Title[タイトルボタン yyyy年MM月]
        Left[左側 list.bullet]
        Right[右側 calendar]
        Scroll[UIScrollView] --> Stack[縦方向の UIStackView]
        Stack --> Pie[homePieView]
        Stack --> Days[日ごとの UICollectionView]
        Days --> DayCell[homeCollectViewCell]
        DayCell --> Row[homeDayRowView]
        Scroll --> AddBtn[追加ボタン +]
        Blur[ぼかし UIVisualEffectView] --> MonthGrid[月の UICollectionView]
        MonthGrid --> MonthHeader[monthCollectViewHeader]
        MonthGrid --> MonthCell[monthCollectViewCell]
    end
    Data[(datas)] --> Days
    Title -->|navTitleTap| Blur
    Left -->|navLeftBar| Drawer[tabLeftView]
    Right -->|navRightCanendar| Calendar[calendarViewcontroller]
    AddBtn -->|addItem| Add[addViewController]
```

## Module: homePieView

切り抜いた 2 つの半円のビューを回転させ、割合を表します。

```mermaid
graph TB
    subgraph homePieView
        Labels[月の支出 / 収入のラベル]
        Base[下地の円 FCC852] --> RightClip[右半分の切り抜き]
        Base --> LeftClip[左半分の切り抜き]
        RightClip --> RightView[rightView 半円]
        LeftClip --> LeftView[leftView 半円]
        Base --> Center[中央の白い円 割合のテキスト]
    end
    Percent[引数 percent] --> Angle[角度 = percent / 100 x 360]
    Angle --> RightView
    Angle --> LeftView
```

## Module: calendarViewcontroller

カレンダーのグリッドは実行時に今月の日付から作られ、その下に記録の表が並びます。

```mermaid
graph TB
    subgraph calendarViewcontroller
        First[初日の曜日 firstDay]
        Last[今月の日数 lastDate]
        Pre[前月の末日 preLastDate]
        List[日付セルの一覧 list]
        Grid[日付の UICollectionView] --> DateCell[calendarCollectionViewCell]
        Table[記録の UITableView] --> RowCell[dataTableViewCell]
    end
    DateExt[Date 拡張 startOfMonth / endOfMonth / endOfPreMonth] --> First
    DateExt --> Last
    DateExt --> Pre
    First --> List
    Last --> List
    Pre --> List
    List --> Grid
    Sample[(非公開のサンプルデータ datas)] --> Table
```

## Module: addViewController

上に収入 / 支出の切り替え、中央にカテゴリのグリッド、下にキーパッドがあります。

```mermaid
graph TB
    subgraph addViewController
        Seg[UISegmentedControl 収入 / 支出]
        Grid[カテゴリの UICollectionView] --> Cell[addCollectionViewCell]
        Pad[numPadView]
    end
    Income[(incomeTypes)] --> Grid
    Cost[(costTypes 未使用)] -.-> Grid
    subgraph numPadView
        DateBar[日付バー 前日 / 日付 / 翌日]
        Field[説明の UITextField + 金額ラベル]
        Keys[数字キー 0-9 00 .]
        Ops[演算子キー ÷ × + - AC ←]
        Enter[Enter キー]
    end
    Pad --> DateBar
    Pad --> Field
    Pad --> Keys
    Pad --> Ops
    Pad --> Enter
```

## Module: tabLeftView

`navigationController.view` に追加されるオーバーレイで、幅は画面の 70% です。

```mermaid
graph TB
    subgraph tabLeftView
        Dim[半透明の暗幕]
        Panel[tabView 白いパネル]
        Panel --> Header[上部の FCC852 ブロック]
        Panel --> Back[戻るボタン]
        Panel --> Head[アバター head]
        Panel --> Name[名前]
        Panel --> Mail[メールを開くボタン]
        Panel --> Social[Github / Linkedin / Facebook / Instagram]
    end
    Assets[(Assets.xcassets のアイコン)] --> Head
    Assets --> Social
```

## Module: PPDExtension

自身を返す UIKit 拡張の集まりで、すべての画面がこのチェーンで組み立てられています。

```mermaid
graph TB
    subgraph PPDExtension
        Index[index.swift vw / vh / safeTop / safeBottom / _ クロージャ]
        View[UIView 外観 / child / layer / rotate]
        Layout[Autolayout Teq / Beq / Leq / Req / Xeq / Weq / Heq]
        Stack[UIStackView]
        Button[UIButton Configuration]
        Label[UILabel / Attribute]
        Collection[UICollectionView]
        Misc[UIColor / UIImage / Date / CGRect / CGSize / CGPoint / CAGradientLayer / UIVisualEffectView]
    end
    View --> Layout
    View --> Stack
    View --> Button
    View --> Label
    View --> Collection
    UIKit[UIKit] --> View
    Index --> Screens[画面とコンポーネント]
    Layout --> Screens
    Button --> Screens
```

## データフロー

```mermaid
sequenceDiagram
    participant User as ユーザー
    participant Home as homeViewController
    participant Data as datas
    participant Cell as homeCollectViewCell
    participant Modal as calendar / add
    Home->>Data: numberOfItemsInSection が datas.count を読み取る
    Home->>Cell: cellForItemAt が date / total を設定
    Cell->>Cell: list から homeDayRowView を作成
    Home->>Home: viewWillAppear が contentSize から高さを再設定
    User->>Home: カレンダーまたは + ボタンをタップ
    Home->>Modal: present(animated: true)
```

## 状態遷移

### 月の選択

```mermaid
stateDiagram-v2
    [*] --> Hidden
    Hidden --> Shown: タイトルをタップ / パネルが下り、0.3 秒後にグリッドを表示
    Shown --> Hidden: タイトルをタップ / グリッドが消え、0.3 秒後にパネルが上がる
```

### ドロワー

```mermaid
stateDiagram-v2
    [*] --> SlidingIn: navLeftBar が tabLeftView を作成
    SlidingIn --> Visible: 0.2 秒で表示し x = 0 へ移動
    Visible --> Dismissed: tabBack で消えて -tabWidth へ戻る（ビュー階層には残る）
```

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
