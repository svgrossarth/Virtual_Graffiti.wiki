# Overview
PermissionsViewControllerhandles system-level permissions on a fresh install of the app. In particular, it is meant to ensure that the user enables Camera permissions, otherwise the app will not work. Location permissions are not explicitly required, so the user may decline it. When the user enables the camera and either enables or disables location permissions, this will transition out.

If location permissions are enabled, the user will be able to save and load drawings from the database. Therefore, the app will transition to ViewController to let the user sign into an account.

If location permissions are disabled, the user will not be able to save and load drawings from the database. Because the user won't be able to make use of these features, signing into an account is not required, and the app can transition to HomeViewController right away.

Unlike most other views in the app, this uses SwiftUI.

# Code Overview
## enum PermissionStatus
Used to determine which SwiftUI View to display.

Cases: `cameraAuthorized, denied, notDetermined`

## SwiftUI Views
- **PermissionsMotherView**: Contains the other views.
- **CameraDeniedView**: Displays when the user denies the camera permission.
- **RequestingCameraView**: Displays information on what the camera is used for.
- **RequestingLocationView**: Displays information on what location is used for.

## ViewRouter
Handles the main logic for displaying ViewControllers and handling permissions
- Members

`objectWillChange = passthroughSubject<ViewRouter, Never>()`: SwiftUI views to refresh when `permissionStatus` is changed.

`viewController : PermissionsViewController?`: Handles transitions.

`initialized : Bool`: If initialized, display the view.

`permissionStatus : PermissionStatus`: Determines which SwiftUI view to display.

- `transitionOut()`: Call the `viewController` to transition to the next view controller.
- `permissionsDenied()`: Sets `permissionStatus` to `PermissionStatus.denied`.
- `deniedButtonPressed()`: Sets `permissionStatus` to `PermissionStatus.notDetermined`.
- `cameraButtonPressed()`: Requests camera authorization.
- `cameraAuthorized()`: Transitions out in the edge case where location permission is already determined, otherwise sets `permissionStatus` to `PermissionStatus.cameraAuthorized`.
- `locationButtonPressed()`: Requests location authorization.
- `locationManagerDidChangeAuthorization()`: Callback function for when location permission gets changed. Transitions out.
- `checkCameraAuthorization() -> Bool`: Returns camera is authorized.
- `checkLocationAuthorization() -> Bool`: Returns location is authorized.
- `checkCameraDetermined() -> Bool`: Returns camera permission is determined.
- `checkLocationDetermined() -> Bool`: Returns location permission is determined.

## PermissionsViewController
Handles initial setup and transitions.

- Members

`viewRouter : ViewRouter`

- `init?(coder: NSCoder)`: Initializes SwiftUI.
- `viewWillAppear(_ animated: Bool)`: Initializes the viewRouter and displays the view. If permissions were already determined, instead call `transitionOut()`.
- `transitionOut()`: Transitions to login if location permissions are enabled, the drawing view otherwise.