# 💗 BabyKicks

A professional, cheerful mobile app that helps moms-to-be track their
baby's movements — hands-free. Whenever mom feels a kick, she simply says
**"BABY"** out loud, and the app recognizes *her own voice* saying that
word and logs the exact date and time. No typing, no counting on fingers.

Built with **Flutter** (one codebase for Android + iOS).

---

## ✨ What's inside

- **Simple signup** — Gmail address or phone number + a password (6+ chars). Accounts are stored securely on-device (salted + hashed passwords), no server required.
- **Pregnancy profile** — baby's age in weeks/months, mom's age, due-date countdown, trimester, and a fun "size of your baby" comparison.
- **Personal voice enrollment** — mom records herself saying "BABY" 3 times. The app builds a private **voiceprint** from those recordings (not the raw audio itself — see [How voice matching works](#-how-voice-matching-works)).
- **Kick Mode** — a big, friendly "listening" screen. Say "BABY" near the phone and, once it's recognized as *your* voice, it's instantly logged with timestamp. A manual "+" button is always available too.
- **Cheerful dashboard** — today's kick count, last-kick time, pregnancy progress bar, and a gentle alert banner if there's been no movement for a long stretch (with guidance to contact a doctor).
- **Insights** — 7-day bar chart, daily average, busiest hours of the day, and today's full activity log.
- **Reminders** — set daily check-in times, with one-tap "add to calendar" (recurring daily event).
- **Permissions flow** — a friendly screen explaining and requesting microphone (required), notifications/clock, and calendar access.
- **Settings** — edit profile, re-record your voice anytime, adjust voice-match sensitivity, change password, manage reminders & permissions.

---

## 🎨 Design

The app's color palette and visual language come directly from the
BabyKicks logo (pink → orange heart with a purple/teal swoosh), used
consistently across gradients, buttons, charts and icons for a warm,
professional, "made for this" feel rather than generic Material defaults.

---

## 🧠 How voice matching works

BabyKicks does **not** send audio anywhere — everything runs on-device:

1. **Enrollment**: when mom records "BABY" three times, each recording is converted into **MFCCs** (Mel-Frequency Cepstral Coefficients) — the standard numeric "shape of a sound" features used in speech/speaker recognition. The raw audio files are deleted immediately after; only these numeric feature sequences are kept, plus a calibrated matching threshold computed from how consistent her three takes were with each other.
2. **Listening (Kick Mode)**: the app records short rolling ~1.6s windows. Each window is trimmed to the actual speech (silence trimming) and converted to MFCCs. These are compared against mom's stored voiceprint using **Dynamic Time Warping (DTW)** — an algorithm that aligns two sequences even if one was spoken faster/slower, which is exactly what happens between enrollment and real-world use.
3. If the DTW distance is below mom's personal threshold (adjustable via the **Sensitivity** slider in Settings), it's logged as a match with a confidence score; temp audio is deleted either way.

This is a lightweight, dependency-free DSP pipeline (custom FFT, Mel filterbank, DCT, DTW — no native ML model download needed), tuned for recognizing **one specific word from one specific person**, which is a much easier and more reliable problem than general speech recognition.

> Note: as with any on-device audio matching system, results depend on background noise and mic quality. The sensitivity slider and "re-record my voice" option in Settings let mom retune it anytime.

---

## 🗂 Project structure

```
babykicks/
├── pubspec.yaml                 # dependencies & app metadata
├── assets/images/                # logo, app icon, adaptive icon
├── lib/
│   ├── main.dart                 # app entry point
│   ├── core/                     # theme, formatting helpers, AppState
│   ├── models/                   # UserAccount, MomProfile, KickEvent, BabySize
│   ├── services/                 # SQLite db, auth, profile/kick/voiceprint repos, permissions
│   ├── audio/                    # MFCC, FFT, DTW matcher, enrollment + live listener engine
│   ├── screens/
│   │   ├── auth/                 # welcome, login, register
│   │   ├── onboarding/           # profile setup, voice enrollment, permissions
│   │   ├── dashboard/            # home dashboard + no-movement alert banner
│   │   ├── kickmode/              # live "say BABY" listening screen
│   │   ├── insights/              # charts & activity log
│   │   └── settings/              # profile edit, reminders, password, etc.
│   └── widgets/                  # shared UI components (buttons, cards, bar chart)
├── test/                         # unit tests for the audio/math/validation logic
└── tool/
    ├── setup.sh                   # one-command native project setup (see below)
    └── patch_platforms.py         # injects required permissions into Android/iOS projects
```

---

## 🚀 Getting started

This project ships as a complete Flutter app: all of its Dart source code,
assets, and configuration. The **native Android/iOS project folders**
(Gradle files, Xcode project, etc.) are generated by the official Flutter
CLI the first time you set it up — that guarantees they always exactly
match your installed Flutter/Android Studio/Xcode toolchain versions
(these folders are large, machine-generated, and go stale quickly if
hand-shipped, so we generate them fresh for you instead).

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (3.22+ recommended) installed and on your `PATH`
- Android Studio (for Android) and/or Xcode (for iOS, Mac only)
- Run `flutter doctor` and resolve anything it flags

### One-command setup

```bash
cd babykicks
bash tool/setup.sh
```

This will:
1. Generate the `android/` and `ios/` native projects (`flutter create .`)
2. Run `flutter pub get`
3. Patch in the permissions BabyKicks needs (microphone, notifications, calendar) into `AndroidManifest.xml` and `Info.plist`
4. Generate the app icon (from the BabyKicks logo) for both platforms

### Run it

```bash
flutter devices        # see what's available (emulator, simulator, physical device)
flutter run
```

### Build release files

```bash
flutter build apk --release          # Android APK
flutter build appbundle --release    # Android App Bundle (for Play Store)
flutter build ios --release          # iOS (requires Xcode on a Mac)
```

### If you'd rather do it by hand

```bash
flutter create --platforms=android,ios --org com.babykicks --project-name babykicks .
flutter pub get
python3 tool/patch_platforms.py
dart run flutter_launcher_icons
```

Or manually add to `android/app/src/main/AndroidManifest.xml` (inside `<manifest>`):
```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
<uses-permission android:name="android.permission.READ_CALENDAR" />
<uses-permission android:name="android.permission.WRITE_CALENDAR" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
```
And to `ios/Runner/Info.plist` (inside the top `<dict>`):
```xml
<key>NSMicrophoneUsageDescription</key>
<string>BabyKicks listens for you saying "BABY" so it can log your baby's movements.</string>
<key>NSCalendarsFullAccessUsageDescription</key>
<string>BabyKicks can add your daily check-in reminders to your calendar.</string>
```

---

## 🧪 Tests

```bash
flutter test
```

Covers the pure-logic pieces that don't need a device: MFCC extraction and
silence trimming, the FFT, DTW distance properties (self-distance ≈ 0,
symmetry, similar-vs-different discrimination), pregnancy-week/trimester/
due-date math, baby-size lookup, and email/phone validation rules.

---

## 🔒 Privacy

- Accounts, pregnancy data and the kick log are stored **only on the
  device**, in a local SQLite database.
- Voice enrollment audio is processed into numeric features and then
  **deleted** — raw recordings of "BABY" are never kept.
- Live-listening audio snippets from Kick Mode are deleted immediately
  after each ~1.6s window is analyzed.

---

## ⚠️ A note on medical guidance

BabyKicks is a convenience tool to help build a consistent habit of
noticing movement — it is **not** a medical device and doesn't replace
professional care. The app's guidance (and this README) encourages
contacting a doctor or midwife promptly if movement patterns change or
stop, consistent with standard prenatal advice, but every pregnancy is
different — when in doubt, call your provider.
