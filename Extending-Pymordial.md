# Extending Pymordial 🛠️

Pymordial is designed to be plug-and-play. If you want to support a new platform (like iOS or a specific Mac application), you can build a custom Device.

### 1. Implement the Protocols
All devices should inherit from the base blueprints:
*   `PymordialDevice`: The base interface for any device.
*   [PymordialVisionDevice](file:///f:/Pymordial/src/pymordial/core/blueprints/vision_device.py#7-40): If your device needs to process images.

### 2. Project Structure
Place your new devices in `src/pymordial/devices/` and register them in the `PymordialController`.

### 3. Example: `PymordialIosDevice`
If you were to build an iOS implementation, you would:
1.  Implement screen capture (via `wda` or similar).
2.  Implement input methods (tap, swipe).
3.  Register it as `controller.ios` in your scripts.

> [!NOTE]
> Detailed API documentation for each method will be added as the framework evolves!
