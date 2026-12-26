# demo-swift-moneybook - 아키텍처

최종 업데이트: 2026-12-26

> [README](./README.ko.md)로 돌아가기

## 개요

```mermaid
graph TB
    App[AppDelegate] --> Scene[SceneDelegate]
    Scene --> Nav[UINavigationController]
    Nav --> Home[homeViewController]
    Home --> Pie[homePieView]
    Home --> Days[일별 기록 CollectionView]
    Home --> Month[월 선택]
    Home -->|navigationController.view에 추가| Drawer[드로어 tabLeftView]
    Home -->|present| Calendar[calendarViewcontroller]
    Home -->|present| Add[addViewController]
    Data[(전역 샘플 데이터 datas)] --> Days
    Ext[PPDExtension] -.-> Home
    Ext -.-> Calendar
    Ext -.-> Add
```

## Module: 실행

`AppDelegate`가 기본 장면 설정을 반환하고 `SceneDelegate`가 코드로 창과 내비게이션 스택을 만듭니다.

```mermaid
graph TB
    subgraph 실행
        A[AppDelegate @main] --> B[UISceneConfiguration Default Configuration]
        B --> C[SceneDelegate.scene willConnectTo]
        C --> D[UIWindow windowScene]
        D --> E[UINavigationController]
        E --> F[homeViewController]
    end
    Plist[Info.plist 장면 설정] --> B
```

## Module: homeViewController

홈 화면은 스크롤 컨테이너, 흐림 효과의 월 선택 패널, 아래쪽 추가 버튼으로 구성됩니다.

```mermaid
graph TB
    subgraph homeViewController
        Title[제목 버튼 yyyy年MM月]
        Left[왼쪽 list.bullet]
        Right[오른쪽 calendar]
        Scroll[UIScrollView] --> Stack[세로 UIStackView]
        Stack --> Pie[homePieView]
        Stack --> Days[일별 UICollectionView]
        Days --> DayCell[homeCollectViewCell]
        DayCell --> Row[homeDayRowView]
        Scroll --> AddBtn[추가 버튼 +]
        Blur[흐림 효과 UIVisualEffectView] --> MonthGrid[월 UICollectionView]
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

잘라낸 반원 뷰 두 개를 회전해 비율을 나타냅니다.

```mermaid
graph TB
    subgraph homePieView
        Labels[월 지출 / 수입 레이블]
        Base[바탕 원 FCC852] --> RightClip[오른쪽 절반 자르기]
        Base --> LeftClip[왼쪽 절반 자르기]
        RightClip --> RightView[rightView 반원]
        LeftClip --> LeftView[leftView 반원]
        Base --> Center[가운데 흰색 원 비율 텍스트]
    end
    Percent[인수 percent] --> Angle[각도 = percent / 100 x 360]
    Angle --> RightView
    Angle --> LeftView
```

## Module: calendarViewcontroller

달력 그리드는 실행 시점에 이번 달을 기준으로 만들어지며 아래에 기록 표가 있습니다.

```mermaid
graph TB
    subgraph calendarViewcontroller
        First[첫날의 요일 firstDay]
        Last[이번 달 일수 lastDate]
        Pre[지난달 마지막 날 preLastDate]
        List[날짜 셀 목록 list]
        Grid[날짜 UICollectionView] --> DateCell[calendarCollectionViewCell]
        Table[기록 UITableView] --> RowCell[dataTableViewCell]
    end
    DateExt[Date 확장 startOfMonth / endOfMonth / endOfPreMonth] --> First
    DateExt --> Last
    DateExt --> Pre
    First --> List
    Last --> List
    Pre --> List
    List --> Grid
    Sample[(비공개 샘플 데이터 datas)] --> Table
```

## Module: addViewController

위에는 수입 / 지출 전환, 가운데에는 카테고리 그리드, 아래에는 키패드가 있습니다.

```mermaid
graph TB
    subgraph addViewController
        Seg[UISegmentedControl 수입 / 지출]
        Grid[카테고리 UICollectionView] --> Cell[addCollectionViewCell]
        Pad[numPadView]
    end
    Income[(incomeTypes)] --> Grid
    Cost[(costTypes 미사용)] -.-> Grid
    subgraph numPadView
        DateBar[날짜 막대 이전 / 날짜 / 다음]
        Field[설명 UITextField + 금액 레이블]
        Keys[숫자 키 0-9 00 .]
        Ops[연산자 키 ÷ × + - AC ←]
        Enter[Enter 키]
    end
    Pad --> DateBar
    Pad --> Field
    Pad --> Keys
    Pad --> Ops
    Pad --> Enter
```

## Module: tabLeftView

`navigationController.view`에 추가되는 오버레이로 너비는 화면의 70%입니다.

```mermaid
graph TB
    subgraph tabLeftView
        Dim[반투명 어두운 레이어]
        Panel[tabView 흰색 패널]
        Panel --> Header[위쪽 FCC852 블록]
        Panel --> Back[뒤로 버튼]
        Panel --> Head[아바타 head]
        Panel --> Name[이름]
        Panel --> Mail[메일 열기 버튼]
        Panel --> Social[Github / Linkedin / Facebook / Instagram]
    end
    Assets[(Assets.xcassets 아이콘)] --> Head
    Assets --> Social
```

## Module: PPDExtension

자신을 반환하는 UIKit 확장 모음으로, 모든 화면이 이 체인으로 만들어집니다.

```mermaid
graph TB
    subgraph PPDExtension
        Index[index.swift vw / vh / safeTop / safeBottom / _ 클로저]
        View[UIView 모양 / child / layer / rotate]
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
    Index --> Screens[화면과 컴포넌트]
    Layout --> Screens
    Button --> Screens
```

## 데이터 흐름

```mermaid
sequenceDiagram
    participant User as 사용자
    participant Home as homeViewController
    participant Data as datas
    participant Cell as homeCollectViewCell
    participant Modal as calendar / add
    Home->>Data: numberOfItemsInSection이 datas.count를 읽음
    Home->>Cell: cellForItemAt이 date / total 설정
    Cell->>Cell: list로 homeDayRowView 생성
    Home->>Home: viewWillAppear가 contentSize로 높이 재설정
    User->>Home: 달력 또는 + 버튼 누르기
    Home->>Modal: present(animated: true)
```

## 상태 전이

### 월 선택

```mermaid
stateDiagram-v2
    [*] --> Hidden
    Hidden --> Shown: 제목 누르기 / 패널이 내려오고 0.3초 뒤 그리드 표시
    Shown --> Hidden: 제목 누르기 / 그리드가 사라지고 0.3초 뒤 패널이 올라감
```

### 드로어

```mermaid
stateDiagram-v2
    [*] --> SlidingIn: navLeftBar가 tabLeftView 생성
    SlidingIn --> Visible: 0.2초 동안 나타나며 x = 0으로 이동
    Visible --> Dismissed: tabBack으로 사라지며 -tabWidth로 돌아감(뷰 계층에는 남음)
```

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
