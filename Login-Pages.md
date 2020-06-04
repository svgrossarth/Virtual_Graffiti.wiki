# Overview
The login page allows you to login in using an account with Virtual Graffiti, Google account, or with Apple Sign In. The view controller allows you to present the sign up view controller and the forgot password view controller.

## ViewController
This view controller is used to programmatically create a customized login page and take care of the the sign in behaviors.

* `roundButtonCorners()`: Rounds the custom buttons for both the Google and Apple sign in buttons.
* `tapViewToDismissKeyboard()`: Add tap gesture to the view to dismiss keyboard
* `createSignUpLabel()`: Programmatically creates a label
* `signUpConstraints()`: Adds constraints to the sign up button
* `createUnderLineText(text: String, button: UIButton)`: Changes the attribute of UIButton
* `createGradientBackground()`: Creates the gradient background for the view controller
* `createAppleIDButton()`: Creates the Apple sign in button
* `startSignInWithAppleFlow()`: The sign in logic that Apple sign in button runs when tapped
* `randomNonceString(length: Int = 32) -> String`: Returns a Nonce string
* `sha256(_ input: String) -> String`: Returns a hash string
* `authorizationController(controller: ASAuthorizationController, didCompleteWithAuthorization authorization: ASAuthorization)`: When signing in to Apple is complete, this function will run attempting to log in. This function will authenticate the apple id and if successful will authenticate the apple credentials through firebase. If the firebase authentication is successful, the app will allow you to log in.
* `authorizationController(controller: ASAuthorizationController, didCompleteWithError error: Error)`: This function will run if there was an error signing in with your Apple account
* `presentationAnchor(for controller: ASAuthorizationController)`: Tells the delegate which window it should present its content
* `sign(_ signIn: GIDSignIn!, didSignInFor user: GIDGoogleUser!, withError error: Error!)`: Authenticate your Google credentials through firebase to sign in.
* `application(_ application: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any]) -> Bool`: Creates an instance of the Google sign in button that handles signing in, specifically used for devices running iOS 9 or higher
* `application(_ application: UIApplication, open url: URL, sourceApplication: String?, annotation: Any) -> Bool`: Creates an instance of the Google sign in button that handles signing in
* `showError(_ message: String)`: Shows user an error
* `validateFields() -> String?`: This function will either returning nil or return an error message if your input fields are invalid
* `loginTapped(_ sender: Any)`: Signs the user in using their email and password. The email and password will be authenticated through firebase and will sign the user in if successful, if not an error will be shown to the user.
* `transitionToHome(userUID: String)`: Transitions to the AR view controller, passing the user's UID from firebase

## ResetPasswordViewController
This view controller programmatically customizes the reset password page. This page will send an email to allow you to reset your password.

* `roundButtonCorners()`: Rounds the button in the view controller
* `tapViewToDismissKeyboard()`: Add tap gesture to the view to dismiss keyboard
* `createGradientBackground()`: Creates the gradient background for the view controller
* `validateField() -> String?`: This function will either returning nil or return an error message if your input fields are invalid
* `resetPasswordTapped(_ sender: Any)`: Will send a password reset email. This function returns an error if the email that was given is invalid
* `transitionToFirstView()`: pops the current view controller to return to the login page
* `showError(_ message: String)`: Shows user an error

## SignUpViewController
This view controller programmatically customizes the sign up page. This page will also create your Virtual Graffiti account.

* `roundButtonCorners()`: Rounds the sign up button
* `tapViewToDismissKeyboard()`: Add tap gesture to the view to dismiss keyboard
* `createGradientBackground()`: Creates the gradient background for the view controller
* `validateFields() -> String?`: This function will either returning nil or return an error message if your input fields are invalid
* `signUpTapped(_ sender: Any)`: Creates a Virtual Graffiti account using your email and password. If an issue occurs while creating an account, and error will be shown to the user
* `showError(_ message: String)`: Shows user an error
* `transitionToHome(userUID: String)`: Transitions to the AR view controller, passing the user's UID from firebase