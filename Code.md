# utils.gd

### Purpose:
`utils.gd` is an Autoload script to provide quick functions all scripts need

### Usage: 
Check `Project > Project Settings > Globals` and make sure `utils.gd` is loaded with the name `Utils`
```gdscript Example
extends Node

func _ready():
    if Utils.has_method("toggle_debug_mode"):
        Utils.toggle_debug_mode()
```

### Functions:
#### toggle_debug_mode() -> void
toggles `debug_mode` to its opposite

