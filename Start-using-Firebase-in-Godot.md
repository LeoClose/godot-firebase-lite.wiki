So, you installed Godot Firebase Lite, and what now?

## Setup a Firebase project

**1) Go to [Firebase console](https://console.firebase.google.com), select "Create a project" and follow the process**

**2) On the newly shown page where it gives you options for creating a different kind of applications, choose the *web* option and follow the process of creating a web application**

**3) You will be given your Firebase configuration that you'll use in the second step**

## Define a constant for your Firebase config
Before using any functions, you should define a constant dictionary that will hold your Firebase configuration data.

**1) Copy the firebaseConfig constant you were shown when you created your web application, or you found in the project settings**

**2) Paste it somewhere at the top of the script you'll first be using Firebase in, or the script that will manage all your Firebase needs**
> [!NOTE]
> Be sure to rename all the keys in the way you add " to them

## Initialize Firebase Godot Lite
After you setup your project and define the firebaseConfig constant the only thing that is left is to start using Firebase Godot Lite

```GDScript
func initialize(config : Dictionary):
```
```GDScript
FirebaseLite.initialize(firebaseConfig)
```