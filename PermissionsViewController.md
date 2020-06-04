Unlike most other View Controllers in this app, this View Controller uses SwiftUI.

# Overview
PermissionsViewController.swift handles system-level permissions on a fresh install of the app. In particular, it is meant to ensure that the user enables Camera permissions, otherwise the app will not work. Location permissions are not explicitly required, so the user may decline it. When the user enables the camera and either enables or disables location permissions, this will transition out.

If location permissions are enabled, the user will be able to save and load drawings from the database. Therefore, the app will transition to ViewController to let the user sign into an account.

If location permissions are disabled, the user will not be able to save and load drawings from the database. Because the user won't be able to make use of these features, signing into an account is not required, and the app can transition to HomeViewController right away.

# Code Overview
## enum PermissionStatus
Used to determine which SwiftUI View to display.

Cases: `cameraAuthorized, denied, notDetermined`

## PermissionsMotherView, CameraDeniedView, RequestingCameraView, RequestingLocationView
SwiftUI Views.

## ViewRouter
Handles the main logic for displaying ViewControllers and handling permissions
* Members

`objectWillChange = passthroughSubject<ViewRouter, Never>()`

`viewController : PermissionsViewController?`

`initialized : Bool`

`permissionStatus : PermissionStatus`

* `transitionOut()`
* `permissionsDenied()`
* `deniedButtonPressed()`
* `cameraButtonPressed()`
* `cameraAuthorized()`
* `locationButtonPressed()`
* `locationManagerDidChangeAuthorization()`
* `checkCameraAuthorization() -> Bool`
* `checkLocationAuthorization() -> Bool`
* `checkCameraDetermined() -> Bool`
* `checkLocationDetermined() -> Bool`

## PermissionsViewController
Handles initial setup and transitions.