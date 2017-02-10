=====================
#### Engine
* Updated party share experience formula
* Fixed debug assertions when using mount on unsupported outfit
* Moved remaining commands to talkactions and dropped support.

#### Features
* Added POSIX signal handling
* Bug reporting is now handled in Lua, check `Player:onReport` event
* NPCs stop moving when no players can see, reducing CPU usage

#### Source code
* File loader refactored to be simpler and faster
* Singletons return by reference instead of pointer
* Cleaned unused variables, functions and assignments

#### Script interface
* Moved some compat functions to metatables
* Added `Player:addPartyCondition` helper for spell scripts
* Added `hasChaseMode()`, `hasSecureMode()` and `getFightMode()` to `Player`
* Added `Game.getClientVersion()` to fetch current client support

#### Data pack
* Updated potions script
* Updated monsters
* Moved illusion and summon creature spells to Lua
* Moved `/raid` and `/reload` talkactions to Lua
