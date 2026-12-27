# KawaiiChat Android APK builder

The actual KawaiiChat HTML has been placed in `www/index.html`. The supplied `11201.png`,
Capacitor configuration, and GitHub Actions APK workflow are included.

## Build
Upload the contents of this ZIP to a GitHub repository, commit to `main`, then open
Actions -> Build Android APK -> latest successful run -> Artifacts and download
`KawaiiChat-debug-apk`. Extract `app-debug.apk` and install it on Android.

## Important functionality note
The HTML expects Firebase configuration to be injected at runtime (`__firebase_config`)
and has an empty Gemini API key. The APK can be built, but Google sign-in, real-time
Firestore chat, and Mika-chan AI responses will not work until you configure a Firebase
project/authentication/Firestore rules and a secure server-side Gemini API integration.
Do not put a private Gemini API key in a publicly distributed HTML/ APK.
