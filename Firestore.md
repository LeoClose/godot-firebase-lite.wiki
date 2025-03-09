## Write data
```GDScript
FirebaseLite.Firestore.write(path : String, data : Dictionary)
```
Example:
```GDScript
FirebaseLite.Firestore.write("collection/document", {"key": "value", "key2": true})
```
## Update data
```GDScript
FirebaseLite.Firestore.update(path : String, data : Dictionary)
```
## Read data
```GDScript
FirebaseLite.Firestore.read(path : String)
```
Example:
```GDScript
var data = await FirebaseLite.Firestore.read("collection/document")
```
## Delete a document
```GDScript
FirebaseLite.Firestore.delete(path : String)
```
## Query
```GDScript
FirebaseLite.Firestore.query(collection: String, field: String, operator: String, values)
```
**valid operators**: LESS_THAN, LESS_THAN_OR_EQUAL, GREATER_THAN, GREATER_THAN_OR_EQUAL, EQUAL, NOT_EQUAL, ARRAY_CONTAINS, IN, ARRAY_CONTAINS_ANY, NOT_IN
Example:
```GDScript
var data = await FirebaseLite.Firestore.query("collection", "key", "EQUAL", "value")
```
[More info about queries](https://github.com/LeoClose/godot-firebase-lite/issues/3#issuecomment-2708975806)