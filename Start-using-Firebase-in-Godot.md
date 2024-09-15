So, you installed Godot Firebase Lite, and what now?

## Setup a Firebase project

**1) Go to [Firebase console](https://console.firebase.google.com), select "Create a project" and follow the process**

**2) On the newly shown page where it gives you options for creating a different kind of applications, choose the *web* option and follow the process of creating a web application**

**3) You will be given your Firebase configuration that you'll use in the second step**

## Define a constant for your Firebase config
Before using any functions, you should define a constant dictionary that will hold your Firebase configuration data.

**1) Copy the firebaseConfig constant you were shown when you created your web application, or you found in the project settings**

**2) Paste it somewhere at the top of the script you'll first be using Firebase in, or the script that will manage all your Firebase needs**

> [!CAUTION]
> Update your constant like example below
```GDScript
const firebaseConfig = {
  apiKey: "AIzaSyC97ArscHNkBkS8m953IdtFGmN3VMmt6JY",
  authDomain: "aoh2mp.firebaseapp.com",
  • • •
```
to:
```GDScript
const firebaseConfig = {
  "apiKey": "AIzaSyC97ArscHNkBkS8m953IdtFGmN3VMmt6JY",
  "authDomain": "aoh2mp.firebaseapp.com",
  • • •
```

## Initialize Firebase Godot Lite
After you setup your project and define the firebaseConfig constant the only thing that is left is to start using Firebase Godot Lite

```GDScript
FirebaseLite.initialize(config : Dictionary)
```
Put this in your _ready function, or whenever you wish to start using the plugin:
```GDScript
FirebaseLite.initialize(firebaseConfig)
```

## Terminate Firebase Godot Lite
If you have to need to continue using Firebase in your project use this function:
```GDScript
FirebaseLite.terminateFirestore()
```

## Stop using specific Firebase product
Authentication, Realtime Database, Firestore and Storage are all initialized together, so if you have no need for any of them you can use this function:
```GDScript
FirebaseLite.terminate(app: String)
```
where the *app* variable is simply the product name passed as a *String*

```GDScript
FirebaseLite.terminate("Realtime Database")
```
