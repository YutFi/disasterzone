
<div align="center">

<img src="screenshots/banner.png" alt="DisasterZone: Disaster awareness for Malaysia. Three phone screens of the web guide: emergency numbers, a readiness checklist and safety tips in dark mode." width="100%" />

<br />

# DisasterZone

**Disaster awareness for Malaysia.**
A community-driven app: people photograph and report nearby incidents (floods, fires, landslides ...), others see them on a feed and a live map, and the app warns you when you get close to a danger zone. It also bundles an emergency-contact guide.

<br />

[![Download APK](https://img.shields.io/badge/Download-Android_APK-3ddc84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/YutFi/disasterzone/releases/latest)
[![Web guide](https://img.shields.io/badge/Open-Web_guide-1565c0?style=for-the-badge&logo=googlechrome&logoColor=white)](https://yutfi.github.io/disasterzone/)
[![Platform](https://img.shields.io/badge/Android_7.0+-API_24-3ddc84?style=for-the-badge)](#install-the-android-app)

![Java](https://img.shields.io/badge/Java_17-ed8b00?style=flat-square&logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android_SDK_36-3ddc84?style=flat-square&logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase_Auth_and_Realtime_DB-ffca28?style=flat-square&logo=firebase&logoColor=black)
![OpenStreetMap](https://img.shields.io/badge/osmdroid-7ebc6f?style=flat-square&logo=openstreetmap&logoColor=white)
![Material](https://img.shields.io/badge/Material_Design-757575?style=flat-square&logo=materialdesign&logoColor=white)

[Versions](#whats-in-each-version) · [Features](#features-android) · [How it works](#how-it-works) · [Install](#install-the-android-app) · [Build](#build-it-yourself) · [Structure](#project-structure) · [Known limits](#known-limits)

<sub>The banner shows the <b>web guide</b> (the part that runs in a browser). The Android app's feed, map and alerts need Firebase, GPS and a phone, so they are not shown.</sub>

</div>

<br />

## What's in each version

| Feature | Android app | Web guide |
| --- | --- | --- |
| Report an incident with a photo | ✅ | – |
| Live community feed, likes, comments | ✅ (Firebase) | – |
| Danger-zone map (1 km radius) and proximity alerts | ✅ | – |
| QR sharing of a post | ✅ | – |
| Emergency numbers (999, DOE lines) | ✅ | ✅ |
| Readiness checklist (saved on device) | – | ✅ |
| Flood, fire and landslide quick tips | – | ✅ |
| Dark mode, animations, no server needed | – | ✅ |

The live feed, map and alerts depend on Firebase and the phone's GPS, camera and notifications, so they exist only in the Android app. The web page is a standalone guide that works on any laptop or phone browser: <https://yutfi.github.io/disasterzone/>. It works once GitHub Pages is switched on (Settings → Pages → Source: **GitHub Actions**).

## Features (Android)

| | |
| --- | --- |
| 🔐 **Accounts** | Email and password sign-up and login (Firebase Authentication). |
| 📸 **Reports** | Camera report with description and location. Posts are stored in Firebase Realtime Database. |
| 📰 **Feed** | Active and inactive disasters, likes, comments and post details. |
| 🗺️ **Danger-zone map** | An OpenStreetMap-based map (osmdroid) with danger zones. |
| 🚨 **Alerts** | A background service raises an alarm notification when you are near a danger zone. |
| 👤 **Notifications and profile** | A notifications screen and a profile screen. |
| ✨ **Animations (new in 2.0)** | Slide and fade transitions between every screen, staggered list entrances, a heart "bounce" on like and an animated login and registration entrance. All of them follow the system *remove animations* setting. |

## How it works

```mermaid
flowchart LR
  A["Reporter<br/>photo, description, location"] --> B[("Firebase<br/>Realtime Database")]
  B --> C["Feed<br/>likes and comments"]
  B --> D["Map<br/>1 km danger zones"]
  E["Background service<br/>GPS"] --> F["Alarm notification<br/>near a danger zone"]
  D --> F
```

1. A signed-in user takes a photo and submits a report with a description and a location. It is stored in Firebase Realtime Database.
2. Everyone sees reports on the feed, and as danger zones (red circles with a 1 km radius) on an OpenStreetMap map.
3. A background service, `NotificationService`, raises an alarm notification when you get near a danger zone. Keep the app installed for this to work.
4. The emergency guide (also available as the web guide) lists the emergency numbers, a readiness checklist and quick tips.

## Install the Android app

1. Open the [latest release](https://github.com/YutFi/disasterzone/releases/latest) on your phone and download `DisasterZone.apk`.
2. Allow "install unknown apps" for your browser when asked, then open the file.
3. If an **older DisasterZone build is installed, uninstall it first**. 2.0 is signed with a different key, so Android will not update over it.

The APK is signed with a fixed, public sideload key stored in the repo (`app/dz-sideload.jks`) so every release has the same signature. It is **not** a Play Store key.

## Build it yourself

Requirements: JDK 17, Android SDK 36 (Android Studio recommended).

```bash
./gradlew assembleRelease     # APK in app/build/outputs/apk/release/
```

CI (`.github/workflows/android-apk.yml`) builds the APK on every push and refreshes the `v2.0` release when `master` is updated. The web guide in `docs/` is deployed by `.github/workflows/pages.yml`.

## Project structure

```text
app/src/main/java/com/example/disasterzone/   Activities, adapters, NotificationService, util/Anim (animations)
app/src/main/res/                             Layouts, drawables, anim/ (screen transitions), themes
app/src/main/assets/guide.html                Emergency guide shown inside the app
docs/index.html                               Web guide (GitHub Pages)
screenshots/                                  README images
```

### Firebase configuration

`app/google-services.json` (project `disasterzone-ae0f7`) is committed so the app builds. Firebase client keys identify the project rather than act as secrets, **but you should protect the project**:

- In the Firebase console set **Realtime Database rules** so only signed-in users can read and write their own data.
- In Google Cloud → APIs & Services → Credentials, **restrict the Android API key** to package `com.example.disasterzone` and the app's signing certificate.
- Using your own Firebase project? Replace `google-services.json` with your own.

## Known limits

- The web guide was tested in headless Chrome (checklist, saved progress, tabs, theme toggle, mobile layout, no console errors).
- The Android project is built by GitHub Actions. **No device or emulator testing** of the app was possible, so please report anything that behaves oddly (especially the new animations).
- The Firebase backend, GPS, camera and notifications could not be exercised outside a real device.
- Emergency numbers and tips are general guidance. Always follow instructions from the authorities.
- ⚠️ **Security note:** a signing keystore that was once committed at the repo root stays visible in the repository's git history. If it was ever used (or will be used) to sign a Play Store release, treat it as compromised and generate a new one.

<div align="center">

<br />

<sub>Built by Ariff Lutfi Bin Shahrim (UiTM).</sub>

<br />

**DisasterZone** · Disaster awareness for Malaysia.

</div>
