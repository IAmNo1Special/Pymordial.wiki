# App Lifecycle & State 🔄

Pymordial uses a standard [StateMachine](file:///f:/Pymordial/src/pymordial/core/state_machine.py#29-112) to ensure your automation only interacts with apps when they are actually ready.

### App Lifecycle Management
Pymordial provides a robust way to manage the state of your application.
- **`CLOSED`**: The app is not running.
- **`LOADING`**: The app has been launched and is initializing.
- **`READY`**: The app is fully loaded and ready for interaction.

#### Automatic Transitions with `ready_element`
When defining a [PymordialApp](file:///f:/Pymordial/src/pymordial/core/app.py#25-229), you can provide a `ready_element`. If set, the framework will automatically transition the app state from `LOADING` to `READY` as soon as that element becomes visible.

```python
# The app will automatically become READY when the "Main Menu" button appears
app = PymordialApp(
    "My Game", 
    "com.example.game",
    ready_element=PymordialImage(label="main_menu", filepath="menu.png")
)
app.open() 
```

---

### BlueStacks Management
The [PymordialBluestacksDevice](file:///f:/Pymordial/src/pymordial/devices/bluestacks_device.py#21-459) provides high-level control over the emulator lifecycle.

- **[open()](file:///f:/Pymordial/src/pymordial/core/blueprints/emulator_device.py#41-45)**: Launches BlueStacks and waits for the ADB connection to become responsive.
- **[close()](file:///f:/Pymordial/src/pymordial/core/app.py#171-192)**: Kills the BlueStacks process and cleans up connections.
- **[open_settings()](file:///f:/Pymordial/src/pymordial/devices/bluestacks_device.py#249-262)**: A convenience method to quickly jump to the BlueStacks Settings app.
- **[is_ready()](file:///f:/Pymordial/src/pymordial/core/blueprints/emulator_device.py#51-55)**: Checks if the emulator is fully initialized and responsive.
