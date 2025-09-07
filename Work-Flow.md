### The start of the work

🟩 = Finished

🟪 = Done but other systems still need to be added to it

🟨 = Work in progress



### **Phase 1: Core Framework**  
These are foundational systems that establish the game's base functionality:  
- 🟪 **Utils**: General-purpose helper functions for math, debugging, and logic.  
- 🟩 **GameConstants**: Stores core values like movement speed or health caps, accessible via `Utils.get_value("key")` [1].
- 🟪 **GameState**: Tracks the game's current mode (e.g., MENU, PLAYING) and level progress, used by SaveManager, SceneManager, and gameplay logic [1].  
- **SceneManager**: Manages scene transitions and loading/unloading, essential for entering the game world from the menu [1].  
- **SaveManager**: Central system for saving/loading game data, can be stubbed initially without a full GameSave implementation [1].  

### **Phase 2: UI & Player Control**  
These systems handle player interaction and UI:  
- **InputManager**: Sets up player input and rebind support, critical for testing gameplay and UI [1].  
- **UIManager**: Manages HUD elements, menus, and transitions like fade-ins/fade-outs, relying on GameState and SceneManager [1].  
- **SettingsManager**: Saves/load player preferences (e.g., volume, controls), optional to implement fully in later stages [1].  

### **Phase 3: Gameplay Systems**  
These systems add depth to gameplay mechanics:  
- **GameSave**: Stores data from systems like GameState, Inventory, and Quests, tying everything together with SaveManager [1].  
- **InventoryManager**: Handles item management and UI integration, testable once UI/Input is functional [1].  
- **QuestManager**: Tracks objectives and progress, often linked to InventoryManager for "collect" quests [1].  
- **AchievementManager**: Tracks milestones and stores achievements in GameSave [1].  
