# utils.gd
### Purpose:
`utils.gd` is an Autoload script to provide quick functions all scripts need
### Usage:
Check `Project > Project Settings > Globals` and make sure `utils.gd` is loaded with the name `Utils`
- Check if function you want to use is loaded
- Call the function
```gdscript Example
extends Node
func _ready():
    if Utils.has_method("toggle_debug_mode"):   # check if function is loaded
        Utils.toggle_debug_mode()               # call the function
```
### Functions:
#### toggle_debug_mode() -> void
```gdscript
func toggle_debug_mode() -> void:
    debug_mode = !debug_mode
    Utils.debug_print("toggled debug mode: " + str(debug_mode))
```
**Description**: Toggles the global `debug_mode` variable to its opposite state (`true` ↔ `false`).  
**Side Effects**: Modifies the `debug_mode` variable and logs the new state using `Utils.debug_print`.  
**Example**:  
```gdscript
extends Node
func _ready():
    if Utils.has_method("toggle_debug_mode"):   # check if function is loaded
        Utils.toggle_debug_mode()               # call the function
```

