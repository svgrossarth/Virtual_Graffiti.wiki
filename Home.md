Welcome to the Virtual_Graffiti wiki!

This Wiki is intended for developers as a reference to lookup the various functions in the code.

This is an iOS app created in XCode, so an Apple development environment is recommended for contributors.

The app opens to the PermissionsViewController, which handles the system-level permissions on a fresh install of the app. The PermissionsViewController transitions to the view controllers associated with logging in and creating an account. If permission to use the device's camera was already given, this will automatically transition.

The base login view controller transitions to the HomeViewController, the main drawing scene in the app. If the user is already logged in, this view controller will automatically transition.