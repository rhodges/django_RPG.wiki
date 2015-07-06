# Models
By building a robust database, it should be possible to emulate most of the needs of a traditional JRPG via simple rest calls.

* Map
  * cell_size Int
  * encounter_percentage Float
  * default_music File
  * encounter_group FK
* Cell
  * map FK
  * x-coord Int
  * y-coord Int
  * image_block FK
  * check_action FK
  * enter_action FK
  * permeability Bool
* ImageBlock
  * bottom_img File
  * top_img File
  * top_image_z Int
  * top-opacity Float
* Character
  * sprite File
  * name Str
  * stats...
  * job_class FK
* JobClass 
  * Name
  * stat_default...
* JobClassRule
  * job_class FK
  * item_class FK
* LevelBonus
  * Character FK
  * Level int
  * stat FK/Str/Choice?
  * value int
  * item FK
  * spell FK
* EncounterGroup
  * map FK
* Action
  * function(?)
* Level
* Enemy
* EnemyInstance
  * enemy_party FK
* EnemyParty
  * encounter_group
* Item
  * equippable
  * item_class FK
  * equip_type (FK/choice)
* SpecialEncounter ???
* Inventory
* InventoryItem
  * inventory FK
* SaveFile
  * state JSON