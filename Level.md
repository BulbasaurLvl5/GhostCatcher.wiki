* contains platforms
* contains between 3 - 12 "targets"
* targets are Area2D that disappear when the player collides
* when all targets are gone the level is completed
* a running time

# targets
* static
* movement following a path
* rotating

# level Data / JSON
* identifier string / name
* player start position
* an x and y size / only width is really needed
* an 1d arrray of tile positions. 2d arrays are not supported by JSON
* a default time
* target positions / dict of target positions and target types (how to access paths?)
* (identifier for the tileset that should be used?)