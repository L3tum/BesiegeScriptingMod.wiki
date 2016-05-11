# Methods you can use when writing your Script

- `Awake` is called immediately after initializing and every time the Script is activated again
- `Start` is called after $Awake, but only once, not on every activation
- `OnGUI` is used to Draw GUIs on the screen, called every frame
- `Update` is called every 'tick', depends on fps
- `LateUpdate` is called after $Update`
- `FixedUpdate` is called on a fixed rate, independent from fps
- `OnLevelWasLoaded` is called when a level was loaded
- `OnDestroy` is called when the script is destroyed, e.g. when you close Besiege
- `OnSimulationToggle` is called when the player starts/stops the Simulation
- `OnLevelWon` is called when the player finished the level