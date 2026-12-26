# demo-swift-moneybook - Documentation

Last updated: 2026-12-26

> Back to [README](../README.md)

## Prerequisites

- macOS with Xcode 14.3 or later (the project has `LastUpgradeCheck = 1430` and needs the iOS 16.4 SDK)
- Swift 5 (`SWIFT_VERSION = 5.0`)
- An iOS 16.4+ simulator or device (`IPHONEOS_DEPLOYMENT_TARGET = 16.4`, iPhone and iPad)
- No third-party dependencies (no Swift Package Manager or CocoaPods)

## Installation

### From Source with Xcode

```bash
git clone https://github.com/pardnio/demo-swift-moneybook.git
cd demo-swift-moneybook
open Moneybook.xcodeproj
```

Select the `Moneybook` target and any iOS 16.4+ simulator in Xcode, then press Run (`⌘R`).

### Command-line Build (Simulator)

```bash
git clone https://github.com/pardnio/demo-swift-moneybook.git
cd demo-swift-moneybook
xcodebuild -project Moneybook.xcodeproj -target Moneybook -sdk iphonesimulator build
```

### Install on a Device

The project uses automatic signing (`CODE_SIGN_STYLE = Automatic`) bound to the original author's `DEVELOPMENT_TEAM` and the bundle identifier `Pardn-Ltd.Moneybook`. Before installing on your own device, switch to your own team and a unique bundle identifier under Signing & Capabilities in Xcode.

## Usage

### Screens

| | | | |
| - | - | - | - |
| ![Home](../image/home.png) | ![Calendar](../image/date.png) | ![Month Picker](../image/month.png) | ![Add](../image/income.png) |
| ![Add](../image/cost.png) | ![Drawer](../image/tab.png) | | |

### Basic

The project contains only the interface and sample data. The app opens on the home screen:

| Action | Result |
|--------|--------|
| Tap the navigation title (`yyyy年MM月`) | Opens or closes the blurred month picker and rotates the title arrow 180 degrees |
| Tap the arrows in the month picker header | Year -1 / +1 |
| Tap `list.bullet` at the top left | Slides in the profile drawer from the left; the back button closes it |
| Tap `calendar` at the top right | Presents the current-month calendar and entry list modally |
| Tap the `+` button at the bottom | Presents the add screen (category grid + keypad) modally |

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
