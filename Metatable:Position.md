No description available at the moment.
### Available methods:
[getDistance(positionEx)](#getDistance)  
[isSightClear(positionEx[, sameFloor = true])](#isSightClear)  
[sendDistanceEffect(positionEx, distanceEffect, player = nil)](#sendDistanceEffect)  
[sendMagicEffect(magicEffect[, player = nil])](#sendMagicEffect)  


***

<a name="getDistance"/>

##### getDistance(positionEx)
> **Description:** N/A  
> **Parameters:** <ul><li>_positionEx_ - _No description_</li></ul>
> **Returns:** N/A  
> **Example:** 
```Lua
local position = Position(...)
position:getDistance(Position())
```
> **Added in version:** 1.0

***

<a name="isSightClear"/>

##### isSightClear(positionEx[, sameFloor = true])
> **Description:** N/A  
> **Parameters:** <ul><li>_positionEx_ - _No description_</li><li>_sameFloor_ - _(optional, default: true)_</li></ul>
> **Returns:** N/A  
> **Example:** 
```Lua
local position = Position(...)
position:isSightClear(Position(), true)
```
> **Added in version:** 1.0

***

<a name="sendDistanceEffect"/>

##### sendDistanceEffect(positionEx, distanceEffect[, player = nil])
> **Description:** N/A  
> **Parameters:** <ul><li>_positionEx_ - _No description_</li><li>_distanceEffect_ - _No description_</li><li>_player_ - _(optional, default: nil)_</li></ul>
> **Returns:** N/A  
> **Example:** 
```Lua
local position = Position(...)
position:sendDistanceEffect(Position(), CONST_ANI_ARROW, nil)
```
> **Added in version:** 1.0

***

<a name="sendMagicEffect"/>

##### sendMagicEffect(magicEffect[, player = nil])
> **Description:** N/A  
> **Parameters:** <ul><li>_magicEffect_ - _No description_</li><li>_player_ - _(optional, default: nil)_</li></ul>
> **Returns:** N/A  
> **Example:** 
```Lua
local position = Position(...)
position:sendMagicEffect(CONST_ME_POFF, nil)
```
> **Added in version:** 1.0