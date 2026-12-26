최종 업데이트: 2026-12-26

> [!NOTE]
> 이 README는 [SKILL](https://github.com/agenvoy/skill-readme-generate)로 생성되었습니다.

***

<p align="center">
<strong>BUILD A WHOLE UIKIT BOOKKEEPING APP IN CHAINS!</strong>
</p>

<p align="center">
<a href="../LICENSE"><img src="https://img.shields.io/github/license/pardnio/demo-swift-moneybook?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="https://demo-swift-moneybook.pardn.io/ko/">문서</a>
</p>

***

> 체이닝 뷰 확장, 애니메이션 지출 파이 차트, 계산기 스타일 입력 키패드를 갖춘 Swift UIKit 가계부 앱 예제

## 목차

- [기능](#기능)
- [아키텍처](#아키텍처)
- [라이선스](#라이선스)
- [Author](#author)

## 기능

> `git clone https://github.com/pardnio/demo-swift-moneybook.git` · [전체 문서](./doc.ko.md)

- **체이닝 UIKit 확장** — 함께 제공되는 PPDExtension은 모든 설정 메서드와 Auto Layout 제약이 자신을 반환하므로 Storyboard 레이아웃 없이 코드만으로 각 화면을 만듭니다.
- **애니메이션 비율 파이** — 마스크한 반원 두 개를 UIViewPropertyAnimator로 차례로 회전해 비율을 그리며, Core Graphics 그리기나 외부 차트 라이브러리를 쓰지 않습니다.
- **위에서 열리는 월 선택** — 내비게이션 제목을 누르면 화살표가 회전하면서 12개월 그리드와 연도 전환이 있는 흐림 효과 패널이 내려옵니다.
- **스스로 배치되는 월간 달력** — 첫날의 요일, 지난달의 끝부분, 주 단위 채움을 실행 시점에 계산해 그리드를 만들고 오늘을 강조합니다.
- **계산기 스타일 입력** — SF Symbols 그리드로 표시한 수입 카테고리 아래에 날짜 전환, 설명 입력란, 연산 키가 있는 키패드를 배치합니다.

## 아키텍처

> [전체 아키텍처](./architecture.ko.md)

```mermaid
graph TB
    Scene[SceneDelegate] --> Nav[UINavigationController]
    Nav --> Home[homeViewController]
    Home --> Pie[homePieView]
    Home --> Month[월 선택]
    Home --> Drawer[드로어 tabLeftView]
    Home -->|present| Calendar[calendarViewcontroller]
    Home -->|present| Add[addViewController]
    Add --> NumPad[numPadView]
    Ext[PPDExtension] -.-> Home
    Ext -.-> Add
```

## 라이선스

이 프로젝트는 [GPL-3.0 LICENSE](../LICENSE)로 배포됩니다.

## Author

Just [open an issue](https://github.com/pardnio/demo-swift-moneybook/issues/new) to share an idea.

<a href="https://github.com/pardnio/demo-swift-moneybook/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/demo-swift-moneybook&cache_bust=2026-12-26" alt="demo-swift-moneybook contributors" />
</a>

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
