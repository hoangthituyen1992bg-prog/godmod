Beta version.

In-game editor and code tool for Minecraft Java 1.20.1 (Fabric), with safety tools.

EDIT DATA
- /x : look at a mob, block, chest or spawner to edit it (sky = yourself)
- "Thế giới" button: time, weather, difficulty, game rules
- Save + Lock keeps entity values from changing

HOOKS (Java agent)
- /x find : show the class and methods of what you look at
- /x dryrun <class> <method> <value> : check a hook before applying it
- /x hook <class> <method> <value> : cancel a method or force its return value
- /x hooks, /x unhook <id> : list hooks and remove one

CODE ACCESS
- /x call <me|look|class> <method> <args> : call a method directly
- /x var <me|look|class> <name> <value> : read or edit a variable
- /x snaps, /x restore [id] : undo /x var changes

SAFETY
- /x reset : remove all hooks and locks
- The world is backed up before the first change (10 newest kept per world)
- Changes are written to logs/latest.log before they run
- /x backup : make a backup now
- /x help : show command syntax

SETUP
- Install Fabric and Fabric API, put the .jar in the mods folder
- For hooks, add this JVM argument: -javaagent:<full path to the mod .jar>

Wrong changes can crash the game or damage your world. Test in a new world first.
