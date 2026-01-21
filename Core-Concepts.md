# Core Architecture 🏗️

Pymordial is built on a hierarchical "Controller-Device" model.

### Core Components

#### 1. The Controller ([PymordialBluestacksController](file:///f:/Pymordial/src/pymordial/core/bluestacks_controller.py#30-581))
The central hub of the framework. It orchestrates all other devices and provides the high-level API you'll use most. It handles:
- App registration and management.
- UI interaction (clicking, finding elements).
- Device coordination (ADB + BlueStacks + Vision).
- Screen streaming.

#### 2. Devices
- **[PymordialAdbDevice](file:///f:/Pymordial/src/pymordial/devices/adb_device.py#28-816)**: Handles low-level Android Debug Bridge commands.
- **[PymordialBluestacksDevice](file:///f:/Pymordial/src/pymordial/devices/bluestacks_device.py#21-459)**: Manages the emulator lifecycle (Startup, Shutdown, Settings).
- **[PymordialUiDevice](file:///f:/Pymordial/src/pymordial/devices/ui_device.py#26-606)**: The brain for visual recognition (Template Matching, OCR, Pixel checks).

#### 3. Elements and Screens
- **[PymordialElement](file:///f:/Pymordial/src/pymordial/core/blueprints/element.py#13-132)**: Abstract base representing any UI element.
- **[PymordialScreen](file:///f:/Pymordial/src/pymordial/core/screen.py#9-107)**: A collection of elements representing a specific state of the app (e.g., "BattleScreen", "Inventory").
- **[PymordialApp](file:///f:/Pymordial/src/pymordial/core/app.py#25-229)**: Represents the Android application itself, holding its screens and managing its lifecycle state.
