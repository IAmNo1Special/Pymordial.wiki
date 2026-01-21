# Extending Pymordial 🛠️

Pymordial is designed to be plug-and-play. If you want to support a new platform (like iOS or a specific Mac application), you can build a custom Device.

### 1. Implement the Protocols
All devices should inherit from the base blueprints:
- [PymordialBridgeDevice](file:///f:/Pymordial/src/pymordial/core/blueprints/bridge_device.py#5-74): For low-level interaction bridges.
- [PymordialEmulatorDevice](file:///f:/Pymordial/src/pymordial/core/blueprints/emulator_device.py#29-60): For lifecycle management of emulators.
- [PymordialVisionDevice](file:///f:/Pymordial/src/pymordial/core/blueprints/vision_device.py#7-40): If your device needs to process images.

### 2. Project Structure
Place your new devices in `src/pymordial/devices/` and register them in the `PymordialController`.

### 3. Example: Custom Controller Pattern
The `PymordialBluestacksController` demonstrates how to orchestrate multiple devices into a single, cohesive API. It composes:
1.  **`adb`**: For reliable low-level Android communication.
2.  **`bluestacks`**: For specialized emulator lifecycle management.
3.  **`ui`**: For computer vision and OCR capabilities.

If you want to support a new platform (e.g., iOS or a native Windows app), you would follow this same composition pattern:

```python
class PymordialIosController:
    def __init__(self):
        # 1. Initialize sub-devices
        self.wda = WebDriverAgentDevice()  # Your custom low-level device
        self.ios_sim = IosSimulatorDevice() # Your custom lifecycle manager
        self.ui = PymordialUiDevice(bridge_device=self.wda) # Re-use Vision!

    # 2. delegate methods
    def click_element(self, element):
        coords = self.find_element(element)
        if coords:
            self.wda.tap(coords)
```

By mimicking `PymordialBluestacksController`, you can extend Pymordial to any platform while keeping the high-level API consistent.