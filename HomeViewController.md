
# HomeViewController

### Overview
This class initialize the DrawState and EditState. It allows switch between editing and drawing. Contains introduction messages for new user and functionality of acuqiring location permission and logging in and out. 

- `viewDidLoad()`: function initializes the eidtState and DrawState. 
- `viewDidAppear(_ animated: Bool)`: view is about to be removed from a view hierarchy.
- `signoutAction(_ sender: Any)`: a button function to either sign in or sign out
- `signOut()`: function to sign out user
- `signIn()`: function to sign in user. check location permission and authorization with users
- `showAppInfo()`: message alert about Virtual Graffiti Functionalities including entering EditState and scanning QRcode
- `checkLocationPermissions()`: message alert to have the permission to get user's location
- `uiSetup ()`: setup UI in EditState
- `viewWillDisappear(_ animated: Bool)`: view is about to be removed from a view hierarchy.
- `changeState(nextState : State)`: function to switch to a specific state
- `pencilButton(_ sender: Any)`: function gets called when pencil button is touched in EditState
- `redButton(_ sender: Any)`: change drawing color to red
- `orangeButton(_ sender: Any)`: change drawing color to orange
- `orangeButton(_ sender: Any)`: change drawing color to orange
- `yellowButton(_ sender: Any)`: change drawing color to yellow
- `greenButton(_ sender: Any)`: change drawing color to green
- `blueButton(_ sender: Any)`: change drawing color to blue
- `colorSelectorButton(_ sender: Any)`: function gets called when color pallete button is touched in EditState
- `eraseButtonTouchUp(_ sender: Any)`: function gets called when eraser button is touched in EditState
- `emojiButtonPressed(_ sender: Any)`: function gets called when emoji button is touched in EditState. activate or deactivate emoji mode
- `removeVC()`: remove EmojiViewController
- `menuButtonTouched(_ sender: Any)`: function gets called when menu bar button is touched in EditState.
- `changeHiddenOfEditMode()`: change buttons visibility
- `undoButton(_ sender: Any)`: function gets called when undo button is touched in EditState
- `redoButton(_ sender: Any)`: function gets called when redo button is touched in EditState
- `distanceSliderValueChange(_ sender: Any)`: function gets called when distance slider is changed in EditState. 
- `distanceSliderTouchUpInside(_ sender: Any)`: function gets called when distance slider is changed in EditState. A touch-up event in the control where the finger is inside the bounds of the control. reference Sphere will make change based on distance value
func distanceSliderTouchUpOutside(_ sender: Any)`:  function gets called when distance slider is changed in EditState. A touch-up event in the control where the finger is outside the bounds of the control. reference Sphere will make change based on distance value
- `widthSliderValueChange(_ sender: Any)`: function gets called when width slider is changed in EditState. 
- `widthSliderTouchUpInside(_ sender: Any)`: function gets called when width slider is changed in EditState. A touch-up event in the control where the finger is inside the bounds of the control.reference Sphere will make change based on width value
- `idthSliderTouchUpOutside(_ sender: Any)`: function gets called when width slider is changed in EditState. A touch-up event in the control where the finger is outside the bounds of the control.reference Sphere will make change based on width value
- `changeEmoji(emoji: Emoji)`: change current emoji based on the user's selection
- `getUpdatedList() ->[Emoji]`: return a list of updated used emoji
- `createReferenceSphere() -> SCNNode: create a SCNNode sphere for width and distance referencing. 
- `touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?)`: Callback function when the user put their finger on the screen. This function enables drawings
- `touchesMoved(_ touches: Set<UITouch>, with event: UIEvent?)`: Callback function when the user moves their finger in both states
- `touchesEnded(_ touches: Set<UITouch>, with event: UIEvent?)`: Callback function when the user lifts their finger in both states
- `changeState()`: switch between states