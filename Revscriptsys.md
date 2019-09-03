Revscriptsys is a new alternative way to register scripts so that you don't need to do it via XML. You just need to place your lua scripts inside `data/scripts/`, or any subfolder of it if you want. Monster scripts are, however, placed in a different path: `data/monsters/lua/` (or any subfolder of it, like before).
This system supports the usage of different metatables in the same script (Actions, MoveEvents, GlobalEvents...). This comes in hand if you do prolonged quests (for example), which otherwise would need separate files for each metatable.
The script must contain a `header` and `footer`, as shown in the following example.

Action `onUse` example:
```lua
local testAction = Action() -- this is our header, the first thing we have to write (except for configuration tables and such)

function testAction.onUse(player, item, fromPosition, target, toPosition, isHotkey) -- now we can design the action itself
	return print("We used this item: " .. item.itemid)
end

testAction:id(2550) -- the item is a scythe
testAction:register() -- this is our footer, it has to be the last function executed
```

### Available metatables:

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

#### Action()
> **Interfaces:** <ul><li>onUse</li></ul>
> **Methods:** <ul><li>[id(ids)](#actionid)</li><li>[aid(aids)](#actionaid)</li><li>[uid(uids)](#actionuid)</li><li>[allowFarUse(bool)](#actionallowfaruse)</li><li>[blockWalls(bool)](#actionblockwalls)</li><li>[checkFloor(bool)](#actioncheckfloor)</li></ul>
> **Example:**
```lua
local action = Action()

function action.onUse(player, item, fromPosition, target, toPosition, isHotkey)
	return true
end

action:id(2550)
action:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="actionid"/>

##### Action:id(id)
> **Description:** <ul><li>Registers the Action by chosen itemid(s)</li></ul>
> **Parameters:** <ul><li>id(s)</li></ul>
> **Returns:** N/A
> **Example:**
```lua
local action = Action()

action:id(1000) -- only registering one itemid
action:id(1000,1001,1002,...) -- registering several itemids
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="actionaid"/>

##### Action:aid(aid)
> **Description:** <ul><li>Registers the Action by chosen actionid(s)</li></ul>
> **Parameters:** <ul><li>aid(s)</li></ul>
> **Returns:** N/A
> **Example:**
```lua
local action = Action()

action:aid(1000) -- only registering one actionid
action:aid(1000,1001,1002,...) -- registering several actionids
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="actionuid"/>

##### Action:uid(uid)
> **Description:** <ul><li>Registers the Action by chosen uniqueid(s)</li></ul>
> **Parameters:** <ul><li>uid(s)</li></ul>
> **Returns:** N/A
> **Example:**
```lua
local action = Action()

action:uid(1000) -- only registering one uniqueid
action:uid(1000,1001,1002,...) -- registering several uniqueids
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="actionallowfaruse"/>

##### Action:allowFarUse(bool)
> **Description:** <ul><li>Determines whether the item can be used on a target from a distance or not.</li><li>default: false</li></ul>
> **Parameters:** <ul><li>boolean value (true or false)</li></ul>
> **Returns:** N/A
> **Example:**
```lua
local action = Action()

action:allowFarUse(true)
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="actionblockwalls"/>

##### Action:blockWalls(bool)
> **Description:** <ul><li>Determines whether the item can be used on a target even if there is a wall between the Player and the target.</li><li>default: true</li></ul>
> **Parameters:** <ul><li>boolean value (true or false)</li></ul>
> **Returns:** N/A
> **Example:**
```lua
local action = Action()

action:blockWalls(false)
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="actioncheckfloor"/>

##### Action:checkFloor(bool)
> **Description:** <ul><li>Determines whether the item must be used on a target which is on the same floor level as the Player's.</li><li>default: true</li></ul>
> **Parameters:** <ul><li>boolean value true/false</li></ul>
> **Returns:** N/A
> **Example:**
```lua
local action = Action()

action:checkFloor(false)
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="creatureevent"/>

#### CreatureEvent("name")
> **Interfaces:** <ul><li>[onLogin(player)](#creatureevent)</li><li>[onLogout(player)](#creatureeventonLogout)</li><li>[onThink(creature, interval)](#creatureeventonthink)</li><li>[onPrepareDeath(creature, killer)](#creatureeventonpreparedeath)</li><li>[onDeath(creature, corpse, lasthitkiller, mostdamagekiller, lasthitunjustified, mostdamageunjustified)](#creatureeventondeath)</li><li>[onKill(creature, target)](#creatureeventonkill)</li><li>[onAdvance(player, skill, oldLevel, newLevel)](#creatureeventonadvance)</li><li>[onModalWindow(player, modalWindowId, buttonId, choiceId)](#creatureeventonmodalwindow)</li><li>[onTextEdit(player, item, text)](#creatureeventontextedit)</li><li>[onHealthChange(creature, attacker, primaryDamage, primaryType, secondaryDamage, secondaryType, origin)](#creatureeventonhealthchange)</li><li>[onManaChange(creature, attacker, primaryDamage, primaryType, secondaryDamage, secondaryType, origin)](#creatureeventonmanachange)</li><li>[onExtendedOpCode(player, opcode, buffer)](#creatureeventonextendedopcode)</li></ul>
> **Methods:** <ul><li>none</li></ul>
> **Example:**
```lua
local creatureevent = CreatureEvent("example")

function creatureevent.onLogin(player)
	return true
end

creatureevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="creatureeventonlogout"/>

##### CreatureEvent("name").onLogout(player)
> **Interface:** <ul><li>onLogout(player)</li></ul>
> **Example:**
```lua
local creatureevent = CreatureEvent("example")

function creatureevent.onLogout(player)
	return true
end

creatureevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="creatureeventonthink"/>

##### CreatureEvent("name").onThink(creature, interval)
> **Interface:** <ul><li>onThink(creature, interval)</li></ul>
> **Example:**
```lua
local creatureevent = CreatureEvent("example")

function creatureevent.onThink(creature, interval)
	return true
end

creatureevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="creatureeventonpreparedeath"/>

##### CreatureEvent("name").onPrepareDeath(creature, killer)
> **Interface:** <ul><li>onPrepareDeath(creature, killer)</li></ul>
> **Example:**
```lua
local creatureevent = CreatureEvent("example")

function creatureevent.onPrepareDeath(creature, killer)
	return true
end

creatureevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="creatureeventondeath"/>

##### CreatureEvent("name").onDeath(creature, corpse, lasthitkiller, mostdamagekiller, lasthitunjustified, mostdamageunjustified)
> **Interface:** <ul><li>onDeath(creature, corpse, lasthitkiller, mostdamagekiller, lasthitunjustified, mostdamageunjustified)</li></ul>
> **Example:**
```lua
local creatureevent = CreatureEvent("example")

function creatureevent.onDeath(creature, corpse, lasthitkiller, mostdamagekiller, lasthitunjustified, mostdamageunjustified)
	return true
end

creatureevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="creatureeventonkill"/>

##### CreatureEvent("name").onKill(creature, target)
> **Interface:** <ul><li>onKill(creature, target)</li></ul>
> **Example:**
```lua
local creatureevent = CreatureEvent("example")

function creatureevent.onKill(creature, target)
	return true
end

creatureevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="creatureeventonadvance"/>

##### CreatureEvent("name").onAdvance(player, skill, oldLevel, newLevel)
> **Interface:** <ul><li>onAdvance(player, skill, oldLevel, newLevel)</li></ul>
> **Example:**
```lua
local creatureevent = CreatureEvent("example")

function creatureevent.onAdvance(player, skill, oldLevel, newLevel)
	return true
end

creatureevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***
***

<a name="creatureeventonmodalwindow"/>

##### CreatureEvent("name").onModalWindow(player, modalWindowId, buttonId, choiceId)
> **Interface:** <ul><li>onModalWindow(player, modalWindowId, buttonId, choiceId)</li></ul>
> **Example:**
```lua
local creatureevent = CreatureEvent("example")

function creatureevent.onModalWindow(player, modalWindowId, buttonId, choiceId)
	return true
end

creatureevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="creatureeventontextedit"/>

##### CreatureEvent("name").onTextEdit(player, item, text)
> **Interface:** <ul><li>onTextEdit(player, item, text)</li></ul>
> **Example:**
```lua
local creatureevent = CreatureEvent("example")

function creatureevent.onTextEdit(player, item, text)
	return true
end

creatureevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="creatureeventonhealthchange"/>

##### CreatureEvent("name").onHealthChange(creature, attacker, primaryDamage, primaryType, secondaryDamage, secondaryType, origin)
> **Interface:** <ul><li>onHealthChange(creature, attacker, primaryDamage, primaryType, secondaryDamage, secondaryType, origin)</li></ul>
> **Example:**
```lua
local creatureevent = CreatureEvent("example")

function creatureevent.onHealthChange(creature, attacker, primaryDamage, primaryType, secondaryDamage, secondaryType, origin)
	return true
end

creatureevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="creatureeventonmanachange"/>

##### CreatureEvent("name").onManaChange(creature, attacker, primaryDamage, primaryType, secondaryDamage, secondaryType, origin)
> **Interface:** <ul><li>onManaChange(creature, attacker, primaryDamage, primaryType, secondaryDamage, secondaryType, origin)</li></ul>
> **Example:**
```lua
local creatureevent = CreatureEvent("example")

function creatureevent.onManaChange(creature, attacker, primaryDamage, primaryType, secondaryDamage, secondaryType, origin)
	return true
end

creatureevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="creatureeventonextendedopcode"/>

##### CreatureEvent("name").onExtendedOpCode(player, opcode, buffer)
> **Interface:** <ul><li>onExtendedOpCode(player, opcode, buffer)</li></ul>
> **Example:**
```lua
local creatureevent = CreatureEvent("example")

function creatureevent.onExtendedOpCode(player, opcode, buffer)
	return true
end

creatureevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="globalevent"/>

#### GlobalEvent("name")
> **Interfaces:** <ul><li>[onThink(interval)](#globalevent)</li><li>[onTime(interval)](#globaleventontime)</li><li>[onStartup()](#globaleventonstartup)</li><li>[onShutdown()](#globaleventonshutdown)</li><li>[onRecord(current, old)](#globaleventonrecord)</li></ul>
> **Methods:** <ul><li>[time(time)](#globaleventontime)</li><li>[interval(ms)](#globalevent)</li></ul>
> **Example:**
```lua
local globalevent = GlobalEvent("example")

function globalevent.onThink(...)
	return true
end

globalevent:interval(1000) -- will be executed every 1000ms
globalevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="globaleventontime"/>

##### GlobalEvent("name").onTime(interval)
> **Interface:** <ul><li>onTime(interval)</li></ul>
> **Example:**
```lua
local globalevent = GlobalEvent("example")

function globalevent.onTime(interval)
	return true
end

globalevent:time("08:00") -- will be executed each day on 8am
globalevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="globaleventonstartup"/>

##### GlobalEvent("name").onStartup()
> **Interface:** <ul><li>onStartup()</li></ul>
> **Example:**
```lua
local globalevent = GlobalEvent("example")

function globalevent.onStartup()
	return true
end

globalevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="globaleventonshutdown"/>

##### GlobalEvent("name").onShutdown()
> **Interface:** <ul><li>onShutdown()</li></ul>
> **Example:**
```lua
local globalevent = GlobalEvent("example")

function globalevent.onShutdown()
	return true
end

globalevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="globaleventonrecord"/>

##### GlobalEvent("name").onRecord(current, old)
> **Interface:** <ul><li>onRecord(current, old)</li></ul>
> **Example:**
```lua
local globalevent = GlobalEvent("example")

function globalevent.onRecord(current, old)
	return true
end

globalevent:register()
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="MonsterType"/>

#### MonsterType("name")
> **Description:** <ul><li>We have created a table masking system, in order to make MonsterTypes easier to maintain/create [example](#monstertypetablemaskingexample)</li></ul>
> **Interfaces:** <ul><li>[onThink(...)](#monstertypeonthink)</li><li>[onAppear(...)](#monstertypeonappear)</li><li>[onDisappear()](#monstertypeondisappear)</li><li>[onMove(...)](#monstertypeonmove)</li><li>[onSay(...)](#monstertypeonsay)</li></ul>
> **Methods:** <ul>
	Create a new MonsterType:
	<li>[Game.createMonsterType(name)](#monstertypeluafunctionexample)</li>
	Boolean functions:
	<li>[isAttackable(bool)](#monstertypeluafunctionexample)</li>
	<li>[isConvinceable(bool)](#monstertypeluafunctionexample)</li>
	<li>[isSummonable(bool)](#monstertypeluafunctionexample)</li>
	<li>[isIllusionable(bool)](#monstertypeluafunctionexample)</li>
	<li>[isHostile(bool)](#monstertypeluafunctionexample)</li>
	<li>[isPushable(bool)](#monstertypeluafunctionexample)</li>
	<li>[isHealthHidden(bool)](#monstertypeluafunctionexample)</li>
	<li>[canPushItems(bool)](#monstertypeluafunctionexample)</li>
	<li>[canPushCreatures(bool)](#monstertypeluafunctionexample)</li>
	<li>[canPushCreatures(bool)](#monstertypeluafunctionexample)</li>
	Integer Functions:
	<li>[health(health)](#monstertypeluafunctionexample)</li>
	<li>[maxHealth(maxHealth)](#monstertypeluafunctionexample)</li>
	<li>[experience(exp)](#monstertypeluafunctionexample)</li>
	<li>[addElement(type, percent)](#monstertypeluafunctionexample)</li>
	<li>[maxSummons(ammount)](#monstertypeluafunctionexample)</li>
	<li>[armor(armor)](#monstertypeluafunctionexample)</li>
	<li>[defense(defense)](#monstertypeluafunctionexample)</li>
	<li>[corpseId(id)](#monstertypeluafunctionexample)</li>
	<li>[manaCost(mana)](#monstertypeluafunctionexample)</li>
	<li>[baseSpeed(speed)](#monstertypeluafunctionexample)</li>
	<li>[light(color, level)](#monstertypeluafunctionexample)</li>
	<li>[staticAttackChance(chance)](#monstertypeluafunctionexample)</li>
	<li>[targetDistance(distance)](#monstertypeluafunctionexample)</li>
	<li>[yellChance(chance)](#monstertypeluafunctionexample)</li>
	<li>[yellSpeedTicks(ticks)](#monstertypeluafunctionexample)</li>
	<li>[changeTargetChance(chance)](#monstertypeluafunctionexample)</li>
	<li>[changeTargetSpeed(interval)](#monstertypeluafunctionexample)</li>
	String Functions:
	<li>[name(name)](#monstertypeluafunctionexample)</li>
	<li>[nameDescription(description)](#monstertypeluafunctionexample)</li>
	<li>[combatImmunity(immunity)](#monstertypeluafunctionexample)</li>
	<li>[conditionImmunity(immunity)](#monstertypeluafunctionexample)</li>
	<li>[addVoice(sentence, interval, chance, yell)](#monstertypeluafunctionexample)</li>
	<li>[registerEvent(name)](#monstertypeluafunctionexample)</li>
	<li>[addSummonname, interval, chance)](#monstertypeluafunctionexample)</li>
	<li>[race(race)](#monstertypeluafunctionexample)</li>
	Get Functions:
	<li>[getAttackList()](#monstertypeluafunctionexample)</li>
	<li>[getDefenseList()](#monstertypeluafunctionexample)</li>
	<li>[getElementList()](#monstertypeluafunctionexample)</li>
	<li>[getVoices()](#monstertypeluafunctionexample)</li>
	<li>[getLoot()](#monstertypeluafunctionexample)</li>
	<li>[getCreatureEvents()](#monstertypeluafunctionexample)</li>
	<li>[getSummonList()](#monstertypeluafunctionexample)</li>
	Userdata Functions:
	<li>[addAttack(monsterspell)](#monstertypeluafunctionexample)</li>
	<li>[addDefense(monsterspell)](#monstertypeluafunctionexample)</li>
	<li>[addLoot(loot)](#monstertypeluafunctionexample)</li>
	<li>[outfit(outfit)](#monstertypeluafunctionexample)</li>
	</ul>
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***

***

<a name="monstertypetablemaskingexample"/>

##### How to create a MonsterType from scratch.
> **Example:**
```lua
local mType = Game.createMonsterType("example")
local monster = {}
monster.description = "an example"
monster.experience = 1
monster.outfit = {
	lookType = 37
}

monster.health = 99200
monster.maxHealth = monster.health
monster.race = "fire"
monster.corpse = 5995
monster.speed = 280
monster.maxSummons = 2

monster.changeTarget = {
	interval = 4*1000,
	chance = 20
}

monster.flags = {
	summonable = false,
	attackable = true,
	hostile = true,
	convinceable = false,
	illusionable = false,
	canPushItems = true,
	canPushCreatures = true,
	targetDistance = 1,
	staticAttackChance = 70
}

monster.summons = {
	{name = "demon", chance = 10, interval = 2*1000}
}

monster.voices = {
	interval = 5000,
	chance = 10,
	{text = "I'm an example", yell = false},
	{text = "You shall bow", yell = false}
}

monster.loot = {
	{id = "gold coin", chance = 60000, maxCount = 100},
	{id = "bag", chance = 60000,
		child = {
			{id = "platinum coin", chance = 60000, maxCount = 100},
			{id = "crystal coin", chance = 60000, maxCount = 100}
		}
	}
}

monster.attacks = {
	{name = "melee", attack = 130, skill = 70, effect = CONST_ME_DRAWBLOOD, interval = 2*1000},
	{name = "energy strike", range = 1, chance = 10, interval = 2*1000, minDamage = -210, maxDamage = -300, target = true},
	{name = "combat", type = COMBAT_MANADRAIN, chance = 10, interval = 2*1000, minDamage = 0, maxDamage = -120, target = true, range = 7, effect = CONST_ME_MAGIC_BLUE},
	{name = "combat", type = COMBAT_FIREDAMAGE, chance = 20, interval = 2*1000, minDamage = -150, maxDamage = -250, radius = 1, target = true, effect = CONST_ME_FIREAREA, shootEffect = CONST_ANI_FIRE},
	{name = "speed", chance = 15, interval = 2*1000, speed = -700, radius = 1, target = true, duration = 30*1000, effect = CONST_ME_MAGIC_RED},
	{name = "firefield", chance = 10, interval = 2*1000, range = 7, radius = 1, target = true, shootEffect = CONST_ANI_FIRE},
	{name = "combat", type = COMBAT_LIFEDRAIN, chance = 10, interval = 2*1000, length = 8, spread = 0, minDamage = -300, maxDamage = -490, effect = CONST_ME_PURPLEENERGY}
}

monster.defenses = {
	defense = 55,
	armor = 55,
	{name = "combat", type = COMBAT_HEALING, chance = 15, interval = 2*1000, minDamage = 180, maxDamage = 250, effect = CONST_ME_MAGIC_BLUE},
	{name = "speed", chance = 15, interval = 2*1000, speed = 320, effect = CONST_ME_MAGIC_RED}
}

monster.elements = {
	{type = COMBAT_PHYSICALDAMAGE, percent = 30},
	{type = COMBAT_DEATHDAMAGE, percent = 30},
	{type = COMBAT_ENERGYDAMAGE, percent = 50},
	{type = COMBAT_EARTHDAMAGE, percent = 40},
	{type = COMBAT_ICEDAMAGE, percent = -10},
	{type = COMBAT_HOLYDAMAGE, percent = -10}
}

monster.immunities = {
	{type = "fire", combat = true, condition = true},
	{type = "drown", condition = true},
	{type = "lifedrain", combat = true},
	{type = "paralyze", condition = true},
	{type = "invisible", condition = true}
}

mType.onThink = function(monster, interval)
	print("I'm thinking")
end

mType.onAppear = function(monster, creature)
	if monster:getId() == creature:getId() then
		print(monster:getId(), creature:getId())
	end
end

mType.onDisappear = function(monster, creature)
	if monster:getId() == creature:getId() then
		print(monster:getId(), creature:getId())
	end
end

mType.onMove = function(monster, creature, fromPosition, toPosition)
	if monster:getId() == creature:getId() then
		print(monster:getId(), creature:getId(), fromPosition, toPosition)
	end
end

mType.onSay = function(monster, creature, type, message)
	print(monster:getId(), creature:getId(), type, message)
end

mType:register(monster)
```
> **Added in version:** 1.3
>
> [[To the top]](#wiki-wrapper)

***
