# SecureView – Android and iOS app project

## Android APK (free, about 5 minutes, no Android Studio needed)
1. Create a free account at github.com and make a new repository.
2. Upload ALL files from this folder (keep the `.github` folder).
3. Open the repository, tap the Actions tab, wait for "Build Android APK" to finish (green tick).
4. Open that run, download the artifact "SecureView-APK", unzip it to get app-debug.apk.
5. Copy the APK to your phone and install it (allow "Install unknown apps" when asked).

This is a debug APK for your own phone. For the Play Store you need a signed release build and a Google Play developer account.

## iOS app
iOS apps can only be built on a Mac with Xcode.
1. On a Mac: `npm install`, then `npx cap add ios`, then `npx cap open ios`.
2. In Xcode > Info.plist add NSCameraUsageDescription and NSMicrophoneUsageDescription.
3. Sign in with an Apple Developer account (99 USD per year) to run on an iPhone or send to TestFlight / App Store.
No Mac? Use a cloud build service such as Codemagic, which also needs the Apple Developer account.

## Free option for iPhone and Android: add to home screen
Open the web app link in Safari (iPhone) or Chrome (Android), tap Share or the menu, then "Add to Home Screen".

## Note
Camera feeds in this version are simulated test scenes. Real CCTV streams (RTSP / P2P) need a streaming gateway or native camera SDK.
