Beta version - not fully tested in game.

In-game editor and code tool for Minecraft Java 1.20.1 (Fabric), with safety tools.

EDIT DATA
- /x : look at a mob, block, chest or spawner to edit it (sky = yourself)
- "Thế giới" button: time, weather, difficulty, game rules
- Save + Lock keeps entity values from changing

HOOKS (Java agent)
- /x find : show the class and methods of what you look at
- /x dryrun <class> <method> <value> : check a hook before applying it
- /x hook <class> <method> <value> : cancel a method or force its return value
- /x hooks : list active hooks
- /x unhook <id> : remove one hook

CODE ACCESS
- /x call <me|look|class> <method> <args> : call a method directly
- /x var <me|look|class> <name> <value> : read or edit a variable
- /x snaps, /x restore [id] : undo /x var changes

SAFETY
- /x reset : remove all hooks and locks
- Your world is backed up to godmod-backups before the first change
- Changes are written to logs/latest.log before they run
- /x backup : make a backup now

SETUP
- Install Fabric and Fabric API, put the .jar in the mods folder
- For hooks, add this JVM argument: -javaagent:<full path to the mod .jar>

Wrong changes can still crash the game. Test in a new world first.
