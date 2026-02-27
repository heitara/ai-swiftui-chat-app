# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

An iOS AI Chat App built with SwiftUI and SwiftData. The app aims to:
- Consume an OpenAI-compatible API
- Provide a native chat interface
- Support tool/function execution
- Deliver a native AI chat experience

**Status:** Early stage — currently a boilerplate Xcode project. Core AI and chat features have not yet been implemented.

## Build & Test

Build for simulator:
```bash
xcodebuild -project AIChatApp.xcodeproj -scheme AIChatApp -destination 'platform=iOS Simulator,name=iPhone 16' build
```

Run unit tests:
```bash
xcodebuild test -project AIChatApp.xcodeproj -scheme AIChatApp -destination 'platform=iOS Simulator,name=iPhone 16'
```

Run a single test:
```bash
xcodebuild test -project AIChatApp.xcodeproj -scheme AIChatApp -destination 'platform=iOS Simulator,name=iPhone 16' -only-testing AIChatAppTests/AIChatAppTests/<TestName>
```

Run UI tests:
```bash
xcodebuild test -project AIChatApp.xcodeproj -scheme AIChatAppUITests -destination 'platform=iOS Simulator,name=iPhone 16'
```

## Project Structure

- `AIChatApp/AIChatAppApp.swift` — App entry point; sets up the SwiftData `ModelContainer`
- `AIChatApp/ContentView.swift` — Root view (currently boilerplate list UI)
- `AIChatApp/Item.swift` — SwiftData model (currently a placeholder `Item` with a `timestamp`)
- `AIChatAppTests/` — Unit tests using Swift Testing (`@Test` macro)
- `AIChatAppUITests/` — XCTest-based UI tests

## Tech Stack

- **UI:** SwiftUI
- **Persistence:** SwiftData
- **Min deployment target:** iOS 26.2
- **Swift version:** 5.0
- **Bundle ID:** `com.apposestudio.AIChatApp`
- **Package management:** Swift Package Manager (SPM) only — no CocoaPods or Carthage

## Planned External Libraries

All libraries must be integrated via SPM. Candidates identified in README:

| Purpose | Library |
|---|---|
| Chat UI | [exyte/Chat](https://github.com/exyte/Chat) or [EnesKaraosman/SwiftyChat](https://github.com/EnesKaraosman/SwiftyChat) |
| OpenAI API | [MacPaw/OpenAI](https://github.com/MacPaw/OpenAI/), [lzell/AIProxySwift](https://github.com/lzell/AIProxySwift), or [dylanshine/openai-kit](https://github.com/dylanshine/openai-kit) |

## Architecture Notes

- SwiftData models go in `AIChatApp/` alongside views for now; consider a `Models/` subfolder as the schema grows.
- The `ModelContainer` is configured in `AIChatAppApp.swift` and injected into the view hierarchy via `.modelContainer(sharedModelContainer)`.
- When adding AI networking, keep API keys out of source — use Xcode's build configuration or a `.xcconfig` file that is git-ignored.
