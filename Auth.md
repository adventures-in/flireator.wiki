# Sign In With Apple 

## Get a displayName

The name is available in the first sign in but not in subsequent sign ins:
- [Cannot get email & name while … | Apple Developer Forums](https://developer.apple.com/forums/thread/121496) 

Does Firebase save the name? 

It seems not, the first entry in the providers list of the userData object has only: 
- providerId:"apple.com"
- uid:"001292..."
- email:"nick.meinhold@gmail.com"

Looks like the way to do it is to call `createProfileChangeRequest()` after signing in with Firebase. See "Update Display Name" in [Integrate ‘Sign in with Apple’ with Firebase Authentication | The Startup](https://medium.com/swlh/integrate-sign-in-with-apple-with-firebase-authentication-db0953b383c4) 

