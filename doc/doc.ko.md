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

이 프로젝트는 인터페이스와 샘플 데이터만 담고 있습니다. 앱을 실행하면 홈 화면이 열립니다.

| 동작 | 결과 |
|--------|--------|
| 내비게이션 제목(`yyyy年MM月`) 누르기 | 흐림 효과의 월 선택 패널을 열거나 닫고 제목의 화살표를 180도 회전 |
| 월 선택 패널 헤더의 화살표 누르기 | 연도 -1 / +1 |
| 왼쪽 위의 `list.bullet` 누르기 | 왼쪽에서 프로필 드로어가 나타나며 뒤로 버튼으로 닫음 |
| 오른쪽 위의 `calendar` 누르기 | 이번 달 달력과 기록 목록을 모달로 표시 |
| 아래쪽의 `+` 버튼 누르기 | 추가 화면(카테고리 그리드와 키패드)을 모달로 표시 |

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
