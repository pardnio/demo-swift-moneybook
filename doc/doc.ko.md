# demo-swift-moneybook - 문서

최종 업데이트: 2026-12-26

> [README](./README.ko.md)로 돌아가기

## 준비 사항

- macOS와 Xcode 14.3 이상(프로젝트 설정은 `LastUpgradeCheck = 1430`이며 iOS 16.4 SDK 필요)
- Swift 5(`SWIFT_VERSION = 5.0`)
- iOS 16.4 이상의 시뮬레이터 또는 기기(`IPHONEOS_DEPLOYMENT_TARGET = 16.4`, iPhone과 iPad)
- 서드파티 의존성 없음(Swift Package Manager와 CocoaPods 미사용)

## 설치

### 소스에서 Xcode로 실행

```bash
git clone https://github.com/pardnio/demo-swift-moneybook.git
cd demo-swift-moneybook
open Moneybook.xcodeproj
```

Xcode에서 `Moneybook` 타깃과 iOS 16.4 이상의 시뮬레이터를 선택하고 Run(`⌘R`)을 누릅니다.

### 명령줄 빌드(시뮬레이터)

```bash
git clone https://github.com/pardnio/demo-swift-moneybook.git
cd demo-swift-moneybook
xcodebuild -project Moneybook.xcodeproj -target Moneybook -sdk iphonesimulator build
```

### 기기에 설치

이 프로젝트는 자동 서명(`CODE_SIGN_STYLE = Automatic`)을 사용하며 원작자의 `DEVELOPMENT_TEAM`과 Bundle Identifier `Pardn-Ltd.Moneybook`에 묶여 있습니다. 자신의 기기에 설치하기 전에 Xcode의 Signing & Capabilities에서 자신의 팀과 고유한 Bundle Identifier로 바꾸세요.

## 사용법

### 화면

| | | | |
| - | - | - | - |
| ![홈](../image/home.png) | ![달력](../image/date.png) | ![월 선택](../image/month.png) | ![추가](../image/income.png) |
| ![추가](../image/cost.png) | ![드로어](../image/tab.png) |  |  |

### 기본

실행하면 `SceneDelegate`가 코드로 창을 만들고 `UINavigationController`로 감싼 `homeViewController`를 루트 화면으로 설정합니다.

| 동작 | 결과 |
|--------|--------|
| 내비게이션 제목(`yyyy年MM月`) 누르기 | 흐림 효과의 월 선택 패널을 열거나 닫고 제목의 화살표를 180도 회전 |
| 월 선택 패널 헤더의 화살표 누르기 | 연도 -1 / +1 |
| 왼쪽 위의 `list.bullet` 누르기 | 왼쪽에서 프로필 드로어가 나타나며 뒤로 버튼으로 닫음 |
| 오른쪽 위의 `calendar` 누르기 | 이번 달 달력과 기록 목록을 모달로 표시 |
| 아래쪽의 `+` 버튼 누르기 | 추가 화면(카테고리 그리드와 키패드)을 모달로 표시 |

### 고급: 샘플 데이터 바꾸기

홈 화면의 일별 기록은 `Moneybook/view/homeViewController.swift`의 최상위 전역 배열 `datas`에서 가져옵니다. 이 배열을 다시 작성하면 홈 내용을 바꿀 수 있습니다. 예:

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

`cellForItemAt`은 각 필드를 `as? String` / `as? Int`로 읽습니다. 타입이 다른 필드는 건너뛰고 레이블은 기본 텍스트를 유지합니다. `list`에 `title`이나 `price`가 없는 항목이 있으면 그날의 나머지 항목은 표시되지 않습니다.

### 고급: 파이 비율 조정하기

`homeViewController.viewDidLoad()`는 고정값으로 파이를 만듭니다.

```swift
let homePieView = homePieView(70);
```

인수는 0~100의 백분율이며 각도로 변환됩니다. 오른쪽 반원이 1.2초 동안 그 각도(최대 180도)까지 회전하고, 약 1.25초 뒤에 왼쪽 반원이 180도를 넘는 부분을 0.4초 동안 회전합니다.

### 고급: PPDExtension으로 뷰 구성하기

모든 화면은 PPDExtension의 체이닝 메서드를 사용합니다. 예를 들어 `UIViewController`에 가운데 정렬된 둥근 버튼을 추가합니다.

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

`UIImage(sys:)`는 failable initializer입니다. SF Symbol이 없으면 `UIButton.img(_:)`는 `_image`(`folder.badge.questionmark`)를 대신 사용합니다.

## 설정 레퍼런스

### 빌드 설정

| 설정 | 값 |
|---------|-------|
| 타깃 | `Moneybook` |
| Bundle Identifier | `Pardn-Ltd.Moneybook` |
| Deployment Target | iOS 16.4 |
| 기기 | iPhone, iPad(`TARGETED_DEVICE_FAMILY = "1,2"`) |
| 버전 | `MARKETING_VERSION = 1.0`, `CURRENT_PROJECT_VERSION = 1` |
| 다중 장면 | 비활성화(`UIApplicationSupportsMultipleScenes = false`) |

### 화면과 컴포넌트

| 파일 | 클래스 | 역할 |
|------|-------|----------------|
| `view/homeViewController.swift` | `homeViewController` | 홈: 파이, 일별 기록, 월 선택, 내비게이션 바 버튼 |
| `view/home/homePieView.swift` | `homePieView` | 월 지출 / 수입 레이블과 애니메이션 비율 파이 |
| `view/home/homeCollectViewCell.swift` | `homeCollectViewCell` | 하루치 카드(날짜 헤더와 합계) |
| `view/home/homeDayRowView.swift` | `homeDayRowView` | 기록 줄(제목과 금액, 첫 줄이 아니면 구분선 표시) |
| `view/home/monthCollectViewCell.swift` | `monthCollectViewCell` | 월 버튼 셀 |
| `view/home/monthCollectViewHeader.swift` | `monthCollectViewHeader` | 이전 / 다음 연도 전환이 있는 연도 헤더 |
| `view/home/tabLeftView.swift` | `tabLeftView` | 왼쪽 드로어: 아바타, 이름, 메일 버튼, 소셜 버튼 |
| `view/calendarViewcontroller.swift` | `calendarViewcontroller` | 이번 달 달력 그리드와 기록 표 |
| `view/calendar/calendarCollectionViewCell.swift` | `calendarCollectionViewCell` | 날짜 셀 |
| `view/calendar/dataTableViewCell.swift` | `dataTableViewCell` | 기록 줄(시간, 제목, 금액) |
| `view/addViewController.swift` | `addViewController` | 추가 화면: 수입 / 지출 전환, 카테고리 그리드, 키패드 |
| `view/add/addCollectionViiewCell.swift` | `addCollectionViewCell` | 카테고리 버튼 셀 |
| `view/add/numPadView.swift` | `numPadView` | 날짜 막대, 설명 입력란, 숫자와 연산자 키, Enter 키 |

### 홈 데이터 구조(`datas`)

| 키 | 타입 | 용도 |
|-----|------|---------|
| `date` | `String` | 하루치 카드의 헤더 텍스트 |
| `total` | `Int` | 카드 오른쪽의 합계. 샘플 데이터는 `price` 키를 쓰므로 합계는 기본 텍스트 `-1234`로 유지됨 |
| `list` | `[[String:Any]]` | 그날의 기록. 각각 `title: String`과 `price: Int`를 가짐 |

### 추가 화면 카테고리

| 목록 | 항목 |
|------|-------|
| `incomeTypes`(표시됨) | 薪水, 獎金, 回饋, 交易, 股票, 租金, 投資, 其他, 新增 |
| `costTypes`(정의만 되고 연결되지 않음) | 娛樂, 日用品, 房租, 醫療, 社交, 禮物, 3C, 其他, 自訂1–3, 新增 |

### 색상 팔레트

| Hex | 용도 |
|-----|-------|
| `#F97473` | 주 색상: 추가 버튼, 선택 상태, 오늘, Enter 키, 금액 |
| `#FCC852` | 보조 색상: 파이 바탕, 세그먼트 선택, 키패드 배경, 드로어 위쪽 배경 |
| `#47B7DF` | 연산자 키, 메일 버튼 |

### PPDExtension 메서드

| 확장 대상 | 메서드 | 설명 |
|---------|---------|-------------|
| 전역 | `vw`, `vh`, `safeTop()`, `safeBottom()` | 화면 너비 / 높이와 현재 key window의 안전 영역 |
| `NSObject` | `_ { }` | 자신에게 설정 클로저를 실행하고 자신을 반환 |
| `UIView` | `init(_:_:_:_:)`, `frame`, `x`, `y`, `alpha`, `radius`, `radius(_:corner:)`, `clip(view:)`, `bg(color:)`, `bg(image:)`, `shadow()`, `border(color:width:)`, `border(vert:width:)`, `child(_:)`, `layer(_:)`, `rotate(angle:)` | 모양, 하위 뷰, 레이어, 회전 |
| `UIView`(Auto Layout) | `Teq`, `Beq`, `Leq`, `Req`, `Xeq`, `Weq`, `Heq` | 앵커 제약을 만들어 활성화하고 `translatesAutoresizingMaskIntoConstraints`를 끔 |
| `UIStackView` | `init(axis:align:fill:gap:)`, `padding(T:/L:/B:/R:)`, `child(_:)`, `child(unsort:)`, `child(_:_:)`, `rm(_:)` | 축, 정렬, 분배, arranged subview |
| `UIButton` | `text`, `font`, `subFont`, `img`, `bg(image:mode:)`, `padding(L:/R:)`, `if(button:_:)`, `touch(down:_:)` | `UIButton.Configuration` 기반의 제목, 이미지, 이벤트 |
| `UILabel` | `text(_:color:align:row:wrap:)`, `font(weight:size:)`, `attr(txt:/clr:/size:weight:/charSpacing:/offset:/align:/minH:)` | 일반 텍스트와 스타일 텍스트 |
| `UICollectionView` | `init(_:_:_:_:_:)`, `proto(_:_:)`, `cell(_:_:)`, `cell(reuse:_:)`, `header(_:_:)`, `padding(vert:/horz:/T:/B:)` | 델리게이트, 등록, content inset |
| `UIVisualEffectView` | `init(style:)` | `UIBlurEffect.Style`로 흐림 효과 뷰 생성 |
| `UIColor` | `init(hex:)`, `init(rgb:)` | `RGB` / `RRGGBB` / `RRGGBBAA` 16진수와 `"r/g/b/a"` 문자열 |
| `UIImage` | `init?(sys:)`, `init?(name:)` | SF Symbols와 에셋 이미지 |
| `Date` | `startOfMonth`, `endOfMonth`, `endOfPreMonth`, `preMonth`, `nextMonth` | 달력에 쓰는 월 경계 |

### 현재 제한 사항

이 프로젝트는 UI 구현 예제입니다.

- 모든 데이터는 코드에 적힌 샘플이며 저장 기능이 없습니다
- 키패드, 카테고리 버튼, 드로어 버튼, 달력 날짜 셀, 월 버튼에는 동작이 연결되어 있지 않습니다
- 추가 화면의 수입 / 지출 전환은 카테고리 목록을 바꾸지 않습니다
- 월 선택에서는 항상 5월이 강조되고 파이 비율은 70%로 고정되어 있습니다

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
