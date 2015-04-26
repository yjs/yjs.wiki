<script src="https://ajax.googleapis.com/ajax/libs/prototype/1.7.2.0/prototype.js"></script>
<style type="text/css">
  .stuff { color: red }
</style>
<i class="stuff">dtrn</i>
  
These are some notes of what We plan to do in the next releases.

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
