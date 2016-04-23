**v2.3.16**

- Update Android variant of camera authorization methods to request CAMERA permission in addition to READ_EXTERNAL_STORAGE. This is due to permission changes in cordova-plugin-camera@2.2.0.

**v2.3.15**

- Add checks for Bluetooth Low Energy (LE) and Bluetooth LE Peripheral Mode to Android
- Fix bug causing getMicrophoneAuthorizationStatus() to always return NOT_DETERMINED

**v2.3.14**

- Add support for checking and requesting microphone access to Android and iOS
- Document current quirks with requestCameraAuthorization() on Android.

**v2.3.13**

- Fix erroneous reference to invalidPermissions. Fixes #42.
- Document deprecation of registerLocationAuthorizationStatusChangeHandler()

**v2.3.12**

- Simplify the handling of user response to location authorization request on iOS. Fixes #35.

**v2.3.11**

- Callback to JS in WebView-agnostic way from iOS native
- Change so only one location permission type is needed more location to be authorized on Android
- Robustify check for UIApplicationOpenSettingsURLString. Fixes #34.
- Update docs regarding requestLocationAuthorization on iOS vs Android. Improves #35 but doesn't entirely fix it.
- Fixed requestCameraAuthorization returning DENIED_ALWAYS when access is granted on Android

**v2.3.10**

- Update documentation regarding Android API version and legacy API 22 branch

**v2.3.9**

- Ensure plugin methods return boolean true/false (not integer 0/1). Fixes #28.



