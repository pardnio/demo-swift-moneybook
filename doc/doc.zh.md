# demo-swift-moneybook - 技術文件

最後更新：2026-12-26

> 返回 [README](./README.zh.md)

## 前置需求

- macOS 並安裝 Xcode 14.3 以上版本（專案 `LastUpgradeCheck = 1430`，需 iOS 16.4 SDK）
- Swift 5（`SWIFT_VERSION = 5.0`）
- iOS 16.4 以上的模擬器或實機（`IPHONEOS_DEPLOYMENT_TARGET = 16.4`，支援 iPhone 與 iPad）
- 無第三方相依套件（未使用 Swift Package Manager 或 CocoaPods）

## 安裝

### 從原始碼以 Xcode 執行

```bash
git clone https://github.com/pardnio/demo-swift-moneybook.git
cd demo-swift-moneybook
open Moneybook.xcodeproj
```

在 Xcode 選擇 `Moneybook` target 與任一 iOS 16.4+ 模擬器，按下 Run（`⌘R`）。

### 以命令列建置（模擬器）

```bash
git clone https://github.com/pardnio/demo-swift-moneybook.git
cd demo-swift-moneybook
xcodebuild -project Moneybook.xcodeproj -target Moneybook -sdk iphonesimulator build
```

### 安裝至實機

專案使用自動簽署（`CODE_SIGN_STYLE = Automatic`），並綁定原作者的 `DEVELOPMENT_TEAM` 與 Bundle Identifier `Pardn-Ltd.Moneybook`。安裝到自己的裝置前，於 Xcode 的 Signing & Capabilities 改為自己的 Team 與唯一的 Bundle Identifier。

## 使用方式

### 畫面

| | | | |
| - | - | - | - |
| ![首頁](../image/home.png) | ![日曆](../image/date.png) | ![月份選擇器](../image/month.png) | ![新增](../image/income.png) |
| ![新增](../image/cost.png) | ![側邊選單](../image/tab.png) | | |

### 基礎操作

專案只包含介面與範例資料。App 啟動後顯示首頁：

| 操作 | 結果 |
|------|------|
| 點擊導覽列標題（`yyyy年MM月`） | 展開／收合毛玻璃月份選擇器，標題箭頭旋轉 180 度 |
| 月份選擇器標頭的左右箭頭 | 年份 -1／+1 |
| 點擊左上 `list.bullet` | 從左側滑出個人側邊選單，點擊返回鍵收合 |
| 點擊右上 `calendar` | 以 modal 呈現當月日曆與明細列表 |
| 點擊底部 `+` 按鈕 | 以 modal 呈現新增畫面（分類網格 + 數字鍵盤） |

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
