# Getting Started 🚀

This guide will help you install Pymordial and verify your setup with a simple BlueStacks connection.

### 1. Installation
We recommend using **uv** for the best experience, but standard **pip** also works.

#### Using uv (Recommended)
```bash
uv add pymordial
```

#### Using pip
```bash
pip install pymordial
```

### 2. BlueStacks Setup (Windows)
1.  Install **BlueStacks 5**.
2.  Open **Settings > Advanced**.
3.  Enable **Android Debug Bridge (ADB)**.
4.  (Optional) Run the built-in setup script to verify installation paths:
    ```bash
    uv run pypmordial-setup
    ```

### 3. Your First Script
Create a file named `hello_pymordial.py` and test the connection:

```python
from pymordial import PymordialController

# Initialize the controller
controller = PymordialController()

# Verify BlueStacks status
if controller.bluestacks.is_ready():
    print("✅ BlueStacks is running!")
    
    # Check ADB connection
    if controller.adb.is_connected():
        print("✅ ADB Connection successful!")
        
        # Take a screenshot to verify vision
        screen = controller.capture_screen()
        print(f"Captured screen: {screen.size}")
else:
    print("⏳ BlueStacks is closed. Attempting to open...")
    controller.bluestacks.open()
```

### 4. Next Steps
Move on to [[Core Concepts]] to learn how to interact with UI elements!
