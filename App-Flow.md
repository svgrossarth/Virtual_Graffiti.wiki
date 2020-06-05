The app opens to the PermissionsViewController, which handles the system-level permissions on a fresh install of the app. The PermissionsViewController transitions to the view controllers associated with logging in and creating an account. If permission to use the device's camera was already given, this will automatically transition.

The base login view controller transitions to the HomeViewController, the main drawing scene in the app. If the user is already logged in, this view controller will automatically transition.

![](https://scontent.fsac1-1.fna.fbcdn.net/v/t1.15752-9/s2048x2048/102757516_570140183932944_2172347179316805632_n.png?_nc_cat=100&_nc_sid=b96e70&_nc_ohc=LV9QOYy0aMQAX_6gz0J&_nc_ht=scontent.fsac1-1.fna&oh=41d91e17b4ba3c7179057608fe7bbf30&oe=5F009454)