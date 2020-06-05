The app opens to the PermissionsViewController, which handles the system-level permissions on a fresh install of the app. The PermissionsViewController transitions to the view controllers associated with logging in and creating an account. If permission to use the device's camera was already given, this will automatically transition.

The base login view controller transitions to the HomeViewController, the main drawing scene in the app. If the user is already logged in, this view controller will automatically transition.

![](https://scontent.fsac1-2.fna.fbcdn.net/v/t1.15752-9/s2048x2048/101814717_297507341286281_6165693894374719488_n.png?_nc_cat=109&_nc_sid=b96e70&_nc_ohc=BKpPxPiLWV4AX8b7XRX&_nc_ht=scontent.fsac1-2.fna&oh=3a40873460140fbc18b5db3b8c7fe0d9&oe=5EFFB09C)