# UI Interaction 👁️

Pymordial provides three ways to "see" and interact with the screen.

### 1. Template Matching ([PymordialImage](file:///f:/Pymordial/src/pymordial/ui/image.py#12-67))
Best for buttons, icons, or static graphics.
*   **[og_resolution](file:///f:/Pymordial/tests/core/test_pymordial_element.py#107-116)**: Always provide the resolution where the screenshot was taken. Pymordial will automatically scale the image to match the current screen.
*   **[confidence](file:///f:/Pymordial/tests/ui/test_pymordial_image.py#71-86)**: Values from `0.0` to `1.0`. Default is usually `0.7`.

```python
start_btn = PymordialImage(
    label="start",
    filepath="assets/start.png",
    og_resolution=(1920, 1080),
    confidence=0.8
)
```

### 2. OCR ([PymordialText](file:///f:/Pymordial/src/pymordial/ui/text.py#10-58))
Best for reading menus, chat logs, or dynamic labels.
*   **Region-based**: You can limit text detection to a specific area to speed up OCR and reduce false positives.

```python
level_txt = PymordialText(label="level", element_text="Level 1")
current_level = controller.read_text(controller.capture_screen())
```

### 3. Color Detection ([PymordialPixel](file:///f:/Pymordial/src/pymordial/ui/pixel.py#11-74))
Ultra-fast. Best for checking state indicators (e.g., "Is the Health Bar green?").
*   **[tolerance](file:///f:/Pymordial/src/pymordial/devices/ui_device.py#139-144)**: Allows for slight variations in color (useful for compressed streams).

```python
health_pixel = PymordialPixel(
    label="health_full",
    position=(100, 55),
    pixel_color=(0, 255, 0),
    tolerance=5
)
```
