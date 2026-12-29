Beta version - not fully tested in game.

In-game editor and code tool for Minecraft Java 1.20.1 (Fabric).

EDIT DATA
- /x : look at a mob, block, chest or spawner to edit it (sky = yourself)
- "Thế giới" button: time, weather, difficulty, game rules
- Save + Lock keeps entity values from changing

HOOK METHODS (Java agent)
- /x find : show the class and methods of what you look at
- /x hook <class> <method> <value> : cancel a method or force its return value
- /x unhook : remove all hooks

CALL AND EDIT CODE
- /x call <me|look|class> <method> <args> : call a method directly
- /x var <me|look|class> <name> <value> : read or edit a variable

SETUP
- Install Fabric and Fabric API, put the .jar in the mods folder
- For hooks, add this JVM argument: -javaagent:<full path to the mod .jar>

Wrong commands can crash the game or damage your world. Back up first.
