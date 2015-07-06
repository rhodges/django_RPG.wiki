# Models
By building a robust database, it should be possible to emulate most of the needs of a traditional JRPG via simple rest calls.

* Map
  * cell_size Int
  * cells [FKs]
  * encounter_percentage Float
  * default_music File
  * encounter_group [FKs]
 