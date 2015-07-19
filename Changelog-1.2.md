=====================
#### Engine
* Decreased memory footprint of static tiles that only have ground
* Refactored network stack with optimizations to the output message pool
* Fixed packet ordering when a network message is re-queued due to pending write
* Fixed a bug with conjured items not decaying
* Fixed potential race conditions in dispatcher and scheduler when shutting down
* Fixed a potential memory leak when reloading monsters

#### Features
* Automatically mount when leaving protection zone if player was mounted when entering protection zone

#### Source code
* Updated pugixml to version 1.6
* Use of newer boost features requires at least boost 1.53.0 to compile

#### Script interface
* New functions
	* ItemType.getDestroyId(self)

#### Data pack
* Added destroyTo attribute to items.xml, which is the item id that an item can be destroyed to
* Fixed a bug with the create_item talk action that was preventing creation of empty fluid containers
