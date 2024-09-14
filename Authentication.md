For some Firebase products, the user will have to be authenticated, or you just wish to authenticate them for your project instead

## Authenticate your users
```GDScript
FirebaseLite.Authentication.initializeAuth(type : int, email : String = "", password : String = "")
```
where *type* is the type of authentication:\
**1 - Anonymous sign up\
2 - Email sign up\
3 - Sign in with password**

## Get user data
```GDScript
FirebaseLite.Authentication.getUserData()
```
returns the kind of response, users local id, last login date, creation date, and last refresh date

## Delete user account
```GDScript
FirebaseLite.Authentication.deleteAccount()
```
Deletes the account of logged in user

## Change user email
```GDScript
FirebaseLite.Authentication.changeEmail(email : String)
```

## Change user password
```GDScript
FirebaseLite.Authentication.changePassword(password : String)
```

## Link user account with email
```GDScript
FirebaseLite.Authentication.linkWithEmail(email : String, password : String)
```

## Send email verification 
```GDScript
FirebaseLite.Authentication.sendEmailVerification()
```

## Update user display name
```GDScript
FirebaseLite.Authentication.updateDisplayName(displayName : String)
```

## Update user photo
```GDScript
FirebaseLite.Authentication.updatePhoto(photoUrl : String)
```