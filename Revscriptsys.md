Revscriptsys is a new way to register your scripts in an easy drag and drop way without the need to register it with xml.  
Basicly you just place your .lua file into `data/scripts/` or any subfolder according to your taste, except for monster files, they go into `data/monsters/lua/`.  
It supports multiple different interface methods to be used in one file (Actions, Moveevents, GlobalEvents, ...) which comes in hand if you do prolonged quests and such which usually would need to be done in different files.  
You certainly have to design your script in a `header` and `footer` way.  
Action `onUse` example:  
```lua
local testAction = Action() -- this would be the `header` first thing we have to write (unless configuration tables and such)

function testAction.onUse(player, item, fromPosition, itemEx, toPosition, isHotkey) -- now we can design the action itself
	return print("We used this item: .." item.itemid)
end

testAction:id(2550) -- the item is a scythe
testAction:register() -- this is our `footer` it has to be the last function executed.
```
### Available methods:
[Action()](#action)  
[CreatureEvent("name")](#creatureevent)  
[GlobalEvent("name")](#globalevent)  
[MonsterType("name")](#monstertype)  
[MoveEvent()](#moveevent)  
[Spell("name")](#spell)  
[TalkAction("words")](#talkaction)  
[Weapon(WEAPON_TYPE)](#weapon)  

***

<a name="action"/>

##### Action()
> **Interface:** <ul><li>onUse</li></ul> 
> **Sub Functions:** <ul><li>[id(ids)](#actionid)</li><li>[aid(aids)](#actionaid)</li><li>[uid(uids)](#actionuid)</li><li>[allowFarUse(bool)](#actionallowfaruse)</li><li>[blockWalls(bool)](#actionblockwalls)</li><li>[checkFloor(bool)](#actioncheckfloor)</li></ul>   
> **Example:** 
```Lua
local action = Action()

function action.onUse(player, item, fromPosition, itemEx, toPosition, isHotkey)
	return true
end

action:id(2550)
action:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="actionid"/>

##### Action():id(id)  
> **Description:** <ul><li>Registers the Action following itemid's</li></ul>  
> **Parameters:** <ul><li>id(s)</li></ul>  
> **Returns:** N/A  
> **Example:**  
```Lua
local action = Action()

action:id(1000) -- only registering 1 itemid
action:id(1000,1001,1002,...) -- registering several itemid's
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="actionaid"/>

##### Action():aid(aid)  
> **Description:** <ul><li>Registers the Action following actionid's</li></ul>  
> **Parameters:** <ul><li>aid(s)</li></ul>  
> **Returns:** N/A  
> **Example:**  
```Lua
local action = Action()

action:aid(1000) -- only registering 1 actionid
action:aid(1000,1001,1002,...) -- registering several actionid's
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="actionuid"/>

##### Action():uid(uid)  
> **Description:** <ul><li>Registers the Action following uniqueid's</li></ul>  
> **Parameters:** <ul><li>uid(s)</li></ul>  
> **Returns:** N/A  
> **Example:**  
```Lua
local action = Action()

action:uid(1000) -- only registering 1 uniqueid
action:uid(1000,1001,1002,...) -- registering several uniqueid's
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="actionallowfaruse"/>

##### Action():allowFarUse(bool)  
> **Description:** <ul><li>This is used for itemEx, it determines if the item can be used from a distance or not.</li><li>default = false</li></ul>  
> **Parameters:** <ul><li>boolean value true/false</li></ul>  
> **Returns:** N/A  
> **Example:**  
```Lua
local action = Action()

action:allowFarUse(true)
action:allowFarUse(false)
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="actionblockwalls"/>

##### Action():blockWalls(bool)  
> **Description:** <ul><li>This is used to check if an action can be performed even if there is a wall between the Player and the action.</li><li>default = true</li></ul>  
> **Parameters:** <ul><li>boolean value true/false</li></ul>  
> **Returns:** N/A  
> **Example:**  
```Lua
local action = Action()

action:blockWalls(true)
action:blockWalls(false)
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="actioncheckfloor"/>

##### Action():checkFloor(bool)  
> **Description:** <ul><li>This is used to check if an action can be performed even if it's executed on different floor than the Player itself.</li><li>default = true</li></ul>  
> **Parameters:** <ul><li>boolean value true/false</li></ul>  
> **Returns:** N/A  
> **Example:**  
```Lua
local action = Action()

action:checkFloor(true)
action:checkFloor(false)
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="creatureevent"/>

##### CreatureEvent("name")
> **Interface:** <ul><li>[onLogin(player)](#creatureevent)</li><li>[onLogout(player)](#creatureeventonLogout)</li><li>[onThink()](#creatureeventonthink)</li><li>[onPrepareDeath(...)](#creatureeventonpreparedeath)</li><li>[onDeath(...)](#creatureeventondeath)</li><li>[onKill(...)](#creatureeventonkill)</li><li>[onAdvance(...)](#creatureeventonadvance)</li><li>[onModalWindow(...)](#creatureeventonmodalwindow)</li><li>[onTextEdit(...)](#creatureeventontextedit)</li><li>[onHealthChange(...)](#creatureeventonhealthchange)</li><li>[onManaChange(...)](#creatureeventonmanachange)</li><li>[onExtendedOpCode()](#creatureeventonextendedopcode)</li></ul> 
> **Sub Functions:** <ul><li>none</li></ul>   
> **Example:** 
```Lua
local creatureevent = CreatureEvent("example")

function creatureevent.onLogin(player)
	return true
end

creatureevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="creatureeventonlogout"/>

##### CreatureEvent().onLogout(player)
> **Interface:** <ul><li>onLogout(player)</li></ul>   
> **Example:** 
```Lua
local creatureevent = CreatureEvent("example")

function creatureevent.onLogout(player)
	return true
end

creatureevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="creatureeventonthink"/>

##### CreatureEvent().onThink(...)
> **Interface:** <ul><li>onThink(...)</li></ul>   
> **Example:** 
```Lua
local creatureevent = CreatureEvent("example")

function creatureevent.onThink(...)
	return true
end

creatureevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="creatureeventonpreparedeath"/>

##### CreatureEvent().onPrepareDeath(...)
> **Interface:** <ul><li>onPrepareDeath(...)</li></ul>   
> **Example:** 
```Lua
local creatureevent = CreatureEvent("example")

function creatureevent.onPrepareDeath(...)
	return true
end

creatureevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="creatureeventondeath"/>

##### CreatureEvent().onDeath(...)
> **Interface:** <ul><li>onDeath(...)</li></ul>   
> **Example:** 
```Lua
local creatureevent = CreatureEvent("example")

function creatureevent.onDeath(...)
	return true
end

creatureevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="creatureeventonkill"/>

##### CreatureEvent().onKill(...)
> **Interface:** <ul><li>onKill(...)</li></ul>   
> **Example:** 
```Lua
local creatureevent = CreatureEvent("example")

function creatureevent.onKill(...)
	return true
end

creatureevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="creatureeventonadvance"/>

##### CreatureEvent().onAdvance(...)
> **Interface:** <ul><li>onAdvance(...)</li></ul>   
> **Example:** 
```Lua
local creatureevent = CreatureEvent("example")

function creatureevent.onAdvance(...)
	return true
end

creatureevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="creatureeventonmodalwindow"/>

##### CreatureEvent().onModalWindow(...)
> **Interface:** <ul><li>onModalWindow(...)</li></ul>   
> **Example:** 
```Lua
local creatureevent = CreatureEvent("example")

function creatureevent.onModalWindow(...)
	return true
end

creatureevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="creatureeventontextedit"/>

##### CreatureEvent().onTextEdit(...)
> **Interface:** <ul><li>onTextEdit(...)</li></ul>   
> **Example:** 
```Lua
local creatureevent = CreatureEvent("example")

function creatureevent.onTextEdit(...)
	return true
end

creatureevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="creatureeventonhealthchange"/>

##### CreatureEvent().onHealthChange(...)
> **Interface:** <ul><li>onHealthChange(...)</li></ul>   
> **Example:** 
```Lua
local creatureevent = CreatureEvent("example")

function creatureevent.onHealthChange(...)
	return true
end

creatureevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="creatureeventonmanachange"/>

##### CreatureEvent().onManaChange(...)
> **Interface:** <ul><li>onManaChange(...)</li></ul>   
> **Example:** 
```Lua
local creatureevent = CreatureEvent("example")

function creatureevent.onManaChange(...)
	return true
end

creatureevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="creatureeventonextendedopcode"/>

##### CreatureEvent().onExtendedOpCode(...)
> **Interface:** <ul><li>onExtendedOpCode(...)</li></ul>   
> **Example:** 
```Lua
local creatureevent = CreatureEvent("example")

function creatureevent.onExtendedOpCode(...)
	return true
end

creatureevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="globalevent"/>

##### GlobalEvent("name")
> **Interface:** <ul><li>[onThink(...)](#globalevent)</li><li>[onTime(...)](#globaleventontime)</li><li>[onStartup()](#globaleventonstartup)</li><li>[onShutdown(...)](#globaleventonshutdown)</li><li>[onRecord(...)](#globaleventonrecord)</li></ul> 
> **Sub Functions:** <ul><li>[time(time)](#globaleventontime)</li><li>[interval(ms)](#globalevent)</li></ul>   
> **Example:** 
```Lua
local globalevent = GlobalEvent("example")

function globalevent.onThink(...)
	return true
end

globalevent:interval(1000) -- will be executed every 1000ms
globalevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="globaleventontime"/>

##### GlobalEvent().onTime(...)
> **Interface:** <ul><li>onTime(...)</li></ul>   
> **Example:** 
```Lua
local globalevent = GlobalEvent("example")

function globalevent.onTime(...)
	return true
end

globalevent:time("08:00") -- will be executed each day on 8am
globalevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="globaleventonstartup"/>

##### GlobalEvent().onStartup(...)
> **Interface:** <ul><li>onStartup(...)</li></ul>   
> **Example:** 
```Lua
local globalevent = GlobalEvent("example")

function globalevent.onStartup(...)
	return true
end

globalevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="globaleventonshutdown"/>

##### GlobalEvent().onShutdown(...)
> **Interface:** <ul><li>onShutdown(...)</li></ul>   
> **Example:** 
```Lua
local globalevent = GlobalEvent("example")

function globalevent.onShutdown(...)
	return true
end

globalevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***

***

<a name="globaleventonrecord"/>

##### GlobalEvent().onRecord(...)
> **Interface:** <ul><li>onRecord(...)</li></ul>   
> **Example:** 
```Lua
local globalevent = GlobalEvent("example")

function globalevent.onRecord(...)
	return true
end

globalevent:register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***