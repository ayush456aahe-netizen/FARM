# MediNearby Android App

MediNearby is a medicine reminder Android app built with Kotlin. It lets users add medicines, dosage instructions, meal timing details, and reminder times. The app stores data locally on the device and shows Android notifications when it is time to take medicine.

## Features
- Add medicine name
- Add dosage / how to eat
- Set reminder time
- Local offline storage
- Android notification reminders
- Mark medicines as taken
- Delete medicines
- Clean Canva-style UI

## Project Structure
- `app/src/main/java/com/medinearby/app/` - Kotlin source files
- `app/src/main/res/layout/` - XML layouts
- `app/src/main/res/drawable/` - UI backgrounds and icons
- `app/src/main/res/values/` - theme, strings, and colors

## Requirements
- Android Studio
- Android SDK
- Kotlin support enabled in Android Studio

## How to Open
1. Download or clone this repository.
2. Open the project in Android Studio.
3. Wait for Gradle sync to finish.
4. Run the app on an emulator or Android device.

## How to Build APK
1. Open the project in Android Studio.
2. Click **Build > Build APK(s)**.
3. Android Studio will generate the APK.

## GitHub Upload
You can upload this whole folder directly to a new GitHub repository.

Suggested repository name:
`medinearby-android`

## Notes
- This app uses local storage for medicine data.
- Notification reminders depend on Android notification permissions and device settings.
- For best results, allow notifications when installing or first opening the app.
