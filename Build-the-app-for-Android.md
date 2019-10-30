# Build the app for Android

No we don't have iOS support yet, but we would like to in far future. This page should explain how to build/run the The Public Transport app !

## Requirements

### Flutter & Dart SDK

We always use the latest stable flutter release and we like you to do so too!

### google-services.json

To gain full functionality, you need to obtain a google-services.json from [Google Firebase](https://firebase.google.com/). This will allow you to use FCM, Analytics and Crashlytics.

Place that file into the `android/app` folder. 


### API Keys

Of course, we can't release API keys. Therefore you have to generate your own API keys. 
Go to the `android/` folder and rename `api.keys.temp` to `api.keys`. 
After that put your Google Maps API keys into the described lines.


### Signing Keys (release build)

This is just important if you want to create a release build. 
At first, generate your [KeyStore](https://developer.android.com/studio/publish/app-signing), and place it into the `android/` folder.
Go to the `android/` folder and rename `key.properties.temp` to `key.properties`, and put your signing values into the described lines.


## Build 
After meeting all build requirements, you can simply run `flutter run --release` or `flutter build <BUILDTYPE>` for releases, or `flutter run` for debug build.