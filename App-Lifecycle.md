# App Lifecycle & State 🔄

Pymordial uses a standard [StateMachine](file:///f:/Pymordial/src/pymordial/core/state_machine.py#29-112) to ensure your automation only interacts with apps when they are actually ready.

### 1. The Three States
*   **`CLOSED`**: The app process is not running.
*   **`LOADING`**: The app is launching, but the "ready marker" hasn't appeared yet.
*   **`READY`**: The app is open and fully interactive.

### 2. The Power of [ready_element](file:///f:/Pymordial/tests/core/test_pymordial_app.py#33-42)
When you define a [PymordialApp](file:///f:/Pymordial/src/pymordial/core/app.py#25-229), you can assign a [ready_element](file:///f:/Pymordial/tests/core/test_pymordial_app.py#33-42). The controller will continuously check for this element to determine when the app has finished loading.

```python
game = PymordialApp(
    app_name="MyGame",
    package_name="com.example.game",
    ready_element=start_button  # Automagically moves to READY when this is seen!
)
```

### 3. Lifecycle Methods
*   `controller.my_app.open()`: Launches the app and waits for the READY state.
*   `controller.my_app.close()`: Force-stops the app.
*   `controller.my_app.is_ready()`: Boolean check for the current state.

