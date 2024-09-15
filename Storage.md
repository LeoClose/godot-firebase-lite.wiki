## Upload a file
```GDScript
FirebaseLite.Storage.upload(file : String, path : String, meta : Dictionary = {})
```
**meta** is optional and can be updated later on,
Example:
```GDScript
FirebaseLite.Storage.upload("path/to/file.png", "folder1/folder2/file.png", {"godotFirebase": "lite"})
```
## Download a file
```GDScript
FirebaseLite.Storage.download(path : String, file : String)
```
Example:
```GDScript
FirebaseLite.Storage.download("path/to/download/from.png", "fileName.png")
```
## Delete a file
```GDScript
FirebaseLite.Storage.delete(path : String)
```
## Add metadata
```GDScript
FirebaseLite.Storage.addMeta(path: String, meta: Dictionary)
```
Example:
```GDScript
FirebaseLite.Storage.addMeta("path/to/file.png", {"godotFirebase": "lite"})
```
## Query
```GDScript
FirebaseLite.Storage.query(path: String, meta: Array)
```