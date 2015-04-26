
##Current Release (0.5)

- [x] Support for custom types
- [x] Publish all existing types in its own repository
- [x] Refactored the operations
- [ ] Improve consistency of terminology: Rather say Structure instead of Operation. Then we would have types & structures.
- [ ] All types/connectors should have a version parameter, that can be used to check if libraries are compatible.
- [ ] Improve documentation.
- [ ] Release on Bower / NPM
- [ ] Remove build folders


## Plans for the 0.6 Release
* Enable you to store operations in a database
  * The database is abstacted, so you can use IndexedDB (in the browser) or redis (on the server)
* Offline editing & rejoin

### Todo
* What is the best choice to store operations with nodejs.
  * We could use redis, or mongodb, .. proposals?
* Find libraries for databases

## Plans for the 0.7 Release
* Undo
  * ... per textfield, per object, per type, per Yjs instance, ..
  * ... without breaking consistency of a data type
  * ... how can we use it in custom data types?
  * ... when offline
  * ... infinite undo
  * ... is contradictory with Garbage Collection. Find a way to solve this

## Plans for the 1.0 Release and above
* Switch to [semver](http://semver.org/)
* More ways to ensure consistency in custom data types.
  * Can be achieved by combining operations to a semantically consistent entity
* Make sure that the size of the messages is minimized as much as possible
* Write Yjs for other languages as well
