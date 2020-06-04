# Overview
The login page allows you to login in using an account with Virtual Graffiti, Google account, or with Apple Sign In. The view controller allows you to present the sign up view controller and the forgot password view controller.

## ViewController
This is where all login for the login page is taken care of. This is also used to programmatically change the view of the login page.
* `roundButtonCorners()`: Rounds the custom buttons for both the Google and Apple sign in buttons.
* `tapViewToDismissKeyboard()`: Add tap gesture to the view to dismiss keyboard
* `createSignUpLabel()`: Programmatically creates a label
* `signUpConstraints()`: Adds constraints to the sign up button
* `createUnderLineText(text: String, button: UIButton)`: Changes the attribute of UIButton
* `createGradientBackground()`: Creates the gradient background for the view controller
* `createAppleIDButton()`: Creates the Apple sign in button
* `startSignInWithAppleFlow()`: This is the sign in logic that Apple sign in button runs when tapped
* ``
