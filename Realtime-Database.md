## Write data
```GDScript
FirebaseLite.RealtimeDatabase.write(path : String, data: Dictionary)
```
Example:
```GDScript
FirebaseLite.RealtimeDatabase.write("godot/firebase", {"lite": true})
```
## Push data
```GDScript
FirebaseLite.RealtimeDatabase.push(path : String, data: Dictionary)
```
## Update data
```GDScript
FirebaseLite.RealtimeDatabase.push(path : String, data: Dictionary)
```
## Read data
```GDScript
FirebaseLite.RealtimeDatabase.read(path : String)
```
Example:
```GDScript
var data = await FirebaseLite.RealtimeDatabase.read("godot/firebase")
```
## Delete data
```GDScript
FirebaseLite.RealtimeDatabase.delete(path : String)
```
## Listen for realtime changes at a specific path
connect these signals in your script (example):
```GDScript
FirebaseLite.RealtimeDatabase.connect("refUpdated", refUpdated) # every change will be handled here
FirebaseLite.RealtimeDatabase.connect("refDeleted", refDeleted) # signal emitted if the path was deleted
```
start listening for changes:
```GDScript
FirebaseLite.RealtimeDatabase.listen(path : String)
```
## Stop listening for realtime changes at a specific path
```GDScript
FirebaseLite.RealtimeDatabase.disconnectRef(path : String)
```