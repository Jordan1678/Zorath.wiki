
# settings.gd  
**Autoload settings Script for Global Settings Management**  

---

## 📌 Overview  
`utils.gd` is an **autoload script** that provides a centralized set of utility functions for debugging, state management, and console output. It is designed to be used globally across your Godot project by setting it as an autoload in **Project Settings > Globals**.  

---

## 🛠️ Autoload Setup  
1. Open **Project > Project Settings > Globals**.  
2. Add `settings.gd` to the autoload list.  
3. Set the **Name** to `Settings` so it becomes a global singleton.  
4. Ensure NO BUGS delete player saves that will suck

---

## **Constants**  
| Constant | Description |  
|---------|-------------|  
| `CONFIG_PATH` | Path to the user-specific config file: `user://settings.cfg`. |  

---

## 🧠 Global Variables  
These variables are accessible globally via `Settings`.  

| Variable         | Type      | Description                          |
|------------------|-----------|--------------------------------------|
| `CONFIG_PATH`    | `const String` | Path to the user-specific config file: `user://settings.cfg` |
| `settings`      | `var`  | Default Settings Values |
| `config`     | `var` | Refrence to user config file |

---

## **Functions**  
### `load_settings()`  
**Description**: Loads settings from `user://settings.cfg`. If the file doesn't exist, uses default values.  
**Parameters**: None  
**Side Effects**:  
- Modifies the `settings` dictionary.  
- Logs "No settings file found, using defaults." if the file is missing (via `Utils.debug_print`).  

```gdscript
func load_settings():
    var err = config.load(CONFIG_PATH)
    if err == OK:
        for key in settings.keys():
            if config.has_section_key(key.get_slice("/", 0), key.get_slice("/", 1)):
                settings[key] = config.get_value(
                    key.get_slice("/", 0), key.get_slice("/", 1), settings[key]
                )
    else:
        if Utils.has_method("debug_print"):
            Utils.debug_print("No settings file found, using defaults.")
```

### `save_settings()`  
**Description**: Saves all current settings to `user://settings.cfg`.  
**Parameters**: None  
**Side Effects**:  
- Writes the `settings` dictionary to the config file.  

```gdscript
func save_settings():
    for key in settings.keys():
        config.set_value(
            key.get_slice("/", 0), key.get_slice("/", 1), settings[key]
        )
    config.save(CONFIG_PATH)
```

### `get_setting(path: String) -> Variant`  
**Description**: Retrieves the value of a specific setting.  
**Parameters**:  
- `path`: Hierarchical key (e.g., `"audio/master_volume"`).  
**Returns**: The value of the setting, or `null` if the key doesn't exist.  

```gdscript
func get_setting(path: String) -> Variant:
    return settings.get(path, null)
```

### `set_setting(path: String, value: Variant)`  
**Description**: Updates a setting and saves it to the config file.  
**Parameters**:  
- `path`: Hierarchical key (e.g., `"audio/master_volume"`).  
- `value`: New value for the setting.  
**Side Effects**:  
- Modifies the `settings` dictionary.  
- Logs "Setting updated: 'path' → value" (via `Utils.debug_print`).  
- Saves the updated settings to the config file.  

```gdscript
func set_setting(path: String, value: Variant):
    settings[path] = value
    if Utils.has_method("debug_print"):
        Utils.debug_print("Setting updated: '%s' → %s" % [path, str(value)])
    save_settings()
```

---

## **Examples**  
### 1. Load and Use Settings  
```gdscript
extends Node

func _ready():
    # Load settings (automatically called in settings.gd)
    var master_volume = Settings.get_setting("audio/master_volume")
    print("Master Volume:", master_volume)
```

### 2. Update a Setting  
```gdscript
extends Node

func _input(event):
    if event.is_action_pressed("toggle_fullscreen"):
        Settings.set_setting("video/fullscreen", !Settings.get_setting("video/fullscreen"))
```

### 3. Check for Default Values  
```gdscript
extends Node

func _ready():
    var is_fullscreen = Settings.get_setting("video/fullscreen")
    if is_fullscreen is null:
        print("Fullscreen setting not found, using default (false).")
```

---

## **Notes**  
- **Hierarchy Format**: Use slashes (`/`) to structure keys (e.g., `"audio/master_volume"`).  
- **Default Values**: The `settings` dictionary contains fallback values if the config file is missing.  
- **Debugging**: Ensure `utils.gd` is autoloaded for logging. Use `Utils.debug_print()` to track changes.  

--- 

**See Also**:  
- [utils.gd](#utils-gd) for utility functions like `debug_print`.  
- [Project Settings > Autoload](https://docs.godotengine.org/en/stable/getting_started/first_project.html#autoloads) for autoload configuration.