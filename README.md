# HisabWise

An Android app for splitting expenses with friends and tracking your own.
Group expenses stay in sync for everyone. Personal ones stay on your phone and work offline.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Realtime%20Database-DD2C00?logo=firebase&logoColor=white)
![Android](https://img.shields.io/badge/Android-8.0+-34A853?logo=android&logoColor=white)

**[Download the APK](release/HisabWise.apk)** (Android 8.0 or newer)

## What it does

| | Private Hisab | Group Hisab |
| --- | --- | --- |
| **For** | Your own spending | Trips, flats and shared bills |
| **Stored** | On your phone, in Room | In Firebase, synced to every member |
| **Offline** | Yes | Needs the internet to sync |
| **Gives you** | A record of your entries | Each person's balance, and who should pay whom |

## How it is built

```mermaid
flowchart LR
    UI["Screens<br/>Jetpack Compose"] --> VM["ViewModels<br/>state as Flow"] --> R["HisabRepository"]
    R --> DB[("Room<br/>private entries")]
    R --> FB[("Firebase<br/>group entries")]
```

| Part | Used |
| --- | --- |
| Interface | Jetpack Compose, Material Design 3 |
| Architecture | MVVM with a repository |
| Dependency injection | Dagger Hilt |
| On the phone | Room, DataStore |
| Online | Firebase Realtime Database and Authentication |
| Background work | Kotlin Coroutines and Flow |

```
app/src/main/java/com/arya/hisabwise/
  data/     Room entities and DAO, Firebase service, repository
  di/       Hilt module
  ui/       one folder per screen: home, create, detail, entries, sign-in
```

## Build it yourself

You need Android Studio (Ladybug or newer) and JDK 17.

```bash
git clone https://github.com/Aryapatel-007/HisabWise.git
```

1. Open the project in Android Studio.
2. Create a Firebase project and put its `google-services.json` in `app/`.
3. Run it on a device or emulator.

## Contributing

Pull requests are welcome.
