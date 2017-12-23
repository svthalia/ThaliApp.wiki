Useful resources
-----------------
Free stock image to be used as profile image in screenshots: https://www.pexels.com/photo/seluathe-of-man-wearing-hat-695799/

Releasing Android
-----------------

### Local machine

Start by setting up the development environment using the [README](https://gitlab.science.ru.nl/thalia/ThaliApp-react/blob/master/README.md), obtain the upload keystore and it's passwords.

0. Update the `versionCode` and `versionName` values in `android/app/build.gradle` and commit
1. Tag your release in Git and write release notes
1. Open a terminal
2. Run `cd android && ./gradlew assembleRelease`
3. Place the upload keystore in the `android` directory
4. Find the location of `apksigner` in your Android SDK directory. It's part of the build tools so it should be in `<android sdk>/build-tools/<tools version>`
5. Run `<location>/apksigner sign -ks upload.keystore --out app-release.apk app/build/outputs/apk/app-release-unsigned.apk`
6. Upload the APK to the Play Store
7. Release!

### Buddybuild

0. Update the `versionCode` and `versionName` values in `android/app/build.gradle` and commit
1. Tag your release in Git and write release notes
2. Go to https://dashboard.buddybuild.com/
3. Find the build that was made of your tag or make one if it doesn't exist
4. Open the build details
5. Open the 'Google Play' tab
6. Select the 'release' variant
7. Select the production track
8. Press 'Publish to the Google Play Store'
7. Profit!


Releasing iOS
-----------------

### Local machine

Start by setting up the development environment using the [README](https://gitlab.science.ru.nl/thalia/ThaliApp-react/blob/master/README.md) and obtain access to Thalia's developer account.

0. Setup the developer account in Xcode and install certificates for distribution
1. Increase the build number value and commit
2. Tag your release in Git and write release notes
3. Select 'ThaliApp Release' scheme and 'Generic iOS Device' as build settings
4. Archive the build
5. Upload the archive to iTunes Connect
6. Open the iTunes Connect website, make the build release ready and submit for review

### Buddybuild

0. Setup the developer account in Xcode and install certificates for distribution
1. Increase the build number value and commit
2. Tag your release in Git and write release notes
3. Go to https://dashboard.buddybuild.com/
4. Find the build that was made of your tag or make one if it doesn't exist
5. Open the build details
6. Open the 'Google Play' tab
7. Press 'Upload to iTunes Connect'
8. Open the iTunes Connect website, make the build release ready and submit for review