# Core Architecture 🏗️

Pymordial is built on a hierarchical "Controller-Device" model.

### 1. PymordialController
The [PymordialController](file:///f:/Pymordial/src/pymordial/core/controller.py#30-577) is the central brain. It orchestrates all connected devices and provides a high-level API for your automation scripts.
*   **Central Storage**: It keeps track of registered [PymordialApp](file:///f:/Pymordial/src/pymordial/core/app.py#25-229) instances.
*   **Unified Vision**: It exposes methods like [is_element_visible()](file:///f:/Pymordial/src/pymordial/core/controller.py#340-413) and [click_element()](file:///f:/Pymordial/src/pymordial/core/controller.py#177-228) that automatically translate between UI elements and device coordinates.

### 2. Devices (The Workers)
Each hardware or software platform is represented as a "Device" plugin:
*   **[adb](file:///f:/Pymordial/tests/devices/test_ui_device_image.py#13-21) (PymordialAdbDevice)**: Handles low-level Android interaction (taps, swipes, shell commands) and screen streaming.
*   **[bluestacks](file:///f:/Pymordial/src/pymordial/core/controller.py#510-519) (PymordialBluestacksDevice)**: Manages the emulator process lifecycle.
*   **[ui](file:///f:/Pymordial/tests/integration/conftest.py#18-22) (PymordialUiDevice)**: The "vision" device. It processes screenshots using OpenCV and Tesseract.

### 3. Elements (The Targets)
Everything you interact with is a subclass of [PymordialElement](file:///f:/Pymordial/src/pymordial/core/blueprints/element.py#13-132):
*   [PymordialImage](file:///f:/Pymordial/src/pymordial/ui/image.py#12-67): A visual asset (PNG).
*   [PymordialText](file:///f:/Pymordial/src/pymordial/ui/text.py#10-58): A string detected via OCR.
*   [PymordialPixel](file:///f:/Pymordial/src/pymordial/ui/pixel.py#11-74): A specific coordinate with an expected color.