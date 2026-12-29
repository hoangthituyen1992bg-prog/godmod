Beta version - not fully tested in game.

In-game editor and method hooker for Minecraft Java 1.20.1 (Fabric).

EDIT DATA
- /x : look at a mob, block, chest or spawner to edit it (sky = yourself)
- "Thế giới" button: time, weather, difficulty, game rules
- Save + Lock keeps entity values from changing

HOOK METHODS (Java agent)
- /x find : show the class and methods of what you look at
- /x hook <class> <method> <value> : cancel a method or force its return value
- /x unhook : restore everything

SETUP
- Install Fabric and Fabric API, put the .jar in the mods folder
- For hooks, add this JVM argument: -javaagent:<full path to the mod .jar>

Wrong edits or hooks can crash the game or damage your world. Back up first.
