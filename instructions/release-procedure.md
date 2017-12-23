Useful resources
-----------------
Free stock image to be used as profile image in screenshots: https://www.pexels.com/photo/seluathe-of-man-wearing-hat-695799/

Releasing Android
-----------------

Start by setting up the development environment using the [README](https://gitlab.science.ru.nl/thalia/ThaliApp-react/blob/master/README.md), obtain the signing keystore and it's passwords.

0. Update the `versionCode` and `versionName` values in `android/app/build.gradle` and commit
1. Tag your release in Git and write release notes
1. Open a terminal
2. Run `cd android && ./gradlew assembleRelease`
3. Place the keystore in the `android` directory
4. Find the location of `apksigner` in your Android SDK directory. It's part of the build tools so it should be in `<android sdk>/build-tools/<tools version>`
5. Run `<location>/apksigner sign -ks thaliapp.keystore --out app-release.apk app/build/outputs/apk/app-release-unsigned.apk`
6. Upload the APK to the Play Store
7. Release!

Releasing iOS
-----------------

This instructions should be added once we have learned how to do this.