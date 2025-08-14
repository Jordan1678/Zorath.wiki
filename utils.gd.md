
# utils.gd  
**Autoload Utility Script for Debugging and Global State Management**  

---

## 📌 Overview  
`utils.gd` is an **autoload script** that provides a centralized set of utility functions for debugging, state management, and console output. It is designed to be used globally across your Godot project by setting it as an autoload in **Project Settings > Globals**.  

---

## 🛠️ Autoload Setup  
1. Open **Project > Project Settings > Globals**.  
2. Add `utils.gd` to the autoload list.  
3. Set the **Name** to `Utils` so it becomes a global singleton.  
4. Ensure the `dev_console` node exists in your scene (or set it up programmatically).  

---

## 🧠 Global Variables  
These variables are accessible globally via `Utils`.  

| Variable         | Type      | Description                          |
|------------------|-----------|--------------------------------------|
| `dev_console`    | `CanvasLayer` | Reference to the debug console node |
| `debug_mode`     | `bool`    | Global flag to enable/disable debug output |
| `debug_tag`      | `String`  | Prefix for debug messages (e.g., `[debug]: `) |

---

## 🛠️ Functions  

### ✅ `toggle_debug_mode()` → `void`  
**Description**: Toggles the global `debug_mode` variable between `true` and `false`.  
**Side Effects**:  
- Updates `debug_mode`.  
- Logs the new state using `Utils.debug_print()`.  
**Example**:  
```gdscript
if Utils.has_method("toggle_debug_mode"):
    Utils.toggle_debug_mode()
```

---

### 📝 `debug_print(text:String)` → `void`  
**Description**: Prints debug messages to the `dev_console` if `debug_mode` is enabled.  
**Parameters**:  
- `text` (String): The message to log.  
**Side Effects**:  
- Outputs to `dev_console` if connected and `debug_mode` is `true`.  
- Falls back to standard console output if `dev_console` is not connected.  
**Example**:  
```gdscript
Utils.debug_print("Player health: 100")
```

---

### 📝 `dev_print(text:String)` → `void`  
**Description**: Prints messages to the `dev_console` if it is connected.  
**Parameters**:  
- `text` (String): The message to log.  
**Side Effects**:  
- Outputs to `dev_console` if connected.  
- Falls back to standard console output if `dev_console` is not connected.  
**Example**:  
```gdscript
Utils.dev_print("Game started")
```

---

## 🧪 Example Usage  

### ✅ Check Function Availability and Call  
```gdscript
extends Node

func _ready():
    if Utils.has_method("toggle_debug_mode"):
        Utils.toggle_debug_mode()
```

### ✅ Log Debug Messages  
```gdscript
func some_function():
    Utils.debug_print("Function called at: " + str(OS.get_ticks()))
```

---

## 📌 Notes  
1. **`dev_console` Setup**: Ensure the `dev_console` node is properly initialized in your scene or set via code.  
2. **Global State**: `debug_mode` affects all scripts using `Utils.debug_print()` and `Utils.dev_print()`.  
3. **Autoload Naming**: Always set the autoload name to `Utils` to access functions via `Utils.method_name()`.  

---

## 📚 Full Code Reference  
```gdscript
extends Node

var dev_console: CanvasLayer
var debug_mode: bool = false
var debug_tag: String = "[debug]: "

func _ready():
    dev_console = get_node("dev_console")

func debug_print(text: String) -> void:
    if dev_console != null and dev_console.has_method("print_to_console") and debug_mode:
        dev_console.call("print_to_console", debug_tag + text)
    else:
        print("[Console not connected] ", debug_tag + text)

func dev_print(text: String) -> void:
    if dev_console and dev_console.has_method("print_to_console"):
        dev_console.call("print_to_console", text)
    else:
        print("[Console not connected] ", text)

func toggle_debug_mode() -> void:
    debug_mode = !debug_mode
    Utils.debug_print("toggled debug mode: " + str(debug_mode))
```

---

## 📌 Final Tips  
- Use `Utils.debug_print()` for conditional debug logs.  
- Use `Utils.dev_print()` for always-on console output.  
- Always verify `dev_console` connectivity before relying on it.  