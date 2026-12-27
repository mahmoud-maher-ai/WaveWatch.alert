# WaveWatch.alert

WaveWatch.alert brings together two parts of a Wi-Fi motion alert project:

- **DrWalls** is ESP32 firmware and a browser interface that use Wi-Fi Channel State Information (CSI) to detect motion. It includes a captive portal for Wi-Fi setup and a live radar page. See [DrWalls/README.md](DrWalls/README.md) for the device workflow and ESP-IDF build instructions.
- **Android app** is a Kotlin app that listens to Firebase Realtime Database alerts and can announce an alert and contact the configured phone number. Its source is under [`app/`](app/).

The complete source tree is available in [`WaveWatch.alert-source.zip`](WaveWatch.alert-source.zip). The archive omits local Wi-Fi credentials and the private Firebase configuration; see the setup instructions below to add Firebase locally.

## Repository layout

```text
app/       Android application source and resources
DrWalls/   ESP32 firmware, browser installer, and device documentation
gradle/    Gradle wrapper and dependency catalog
```

## Android app

Open this directory in Android Studio, or build from the command line with the Gradle wrapper:

```bash
./gradlew assembleDebug
```

The Android project uses Firebase Realtime Database. To build it, copy `app/google-services.example.json` to `app/google-services.json` and replace the placeholders with the Android app's values from Firebase Console. The real configuration file is ignored by Git. The alert destination and location text are configured in `MainActivity.kt`.

## DrWalls firmware

DrWalls uses ESP-IDF. Follow the instructions in [DrWalls/README.md](DrWalls/README.md). On first start, the device opens the `DrWalls-Setup` network; enter the local Wi-Fi details in its setup portal. Saved Wi-Fi configuration stays on the ESP32 and is not included in this repository.

## Notes

DrWalls is an experimental motion-sensing project. Detection can vary with device and router placement, the room, and Wi-Fi interference.
