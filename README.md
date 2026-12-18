# NFC Deck Tracker

A Flutter app for building trading card game (TCG) decks and tracking them during play with NFC tags. Bachelor's thesis, Silpakorn University.

## Screenshots

![Screenshot](nfc-deck-tracker.png)

## Features

- **Deck Building**: Build decks across multiple games.
- **Card Search**: Search cards through public game APIs or custom collections.
- **Custom Cards**: Create your own cards with images.
- **NFC Tracking**: Track a deck in real time by scanning NFC tags.
- **Match History**: Review match history and deck usage statistics.
- **Languages**: English, Japanese, and Thai.

## Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/NsamaX/NFC-Deck-Tracker.git
   ```

2. **Prerequisites**
   - Flutter 3.41.1
   - JDK 21
   - Android SDK 36
   - A physical device for NFC scanning

3. **Set Up**
   - **Guest mode** runs fully offline with local storage. No Firebase, Supabase, or `.env` values are needed, but Google sign-in, remote card catalogs, cloud sync, and record sharing are unavailable.
   - **Online mode** needs:
     1. `.env` copied from `.env.example`, with `SUPABASE_URL` and `SUPABASE_ANON_KEY`. Use the anon key only; `.env` is bundled into the app.
     2. `android/app/google-services.json` or `ios/Runner/GoogleService-Info.plist`.
   - Release builds also need `android/key.properties` and a keystore.

4. **Run**
   ```bash
   flutter run --dart-define=GUEST_MODE=true   # guest mode
   flutter run                                 # online mode
   ```
   On Windows, `scripts/run-guest.ps1` runs guest mode with an Android SDK, JDK, and emulator placed in the ignored `.local/` directory:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\scripts\run-guest.ps1
   ```
   `-BuildOnly` builds an x86_64 debug APK; `-DeviceId <id>` runs on a connected device. To use the same environment manually, run `. .\scripts\android-env.ps1` first.

## Development

```powershell
dart run tool/verify.dart
flutter test --dart-define=GUEST_MODE=true
flutter test integration_test/guest_app_test.dart -d emulator-5554 --dart-define=GUEST_MODE=true
```

`verify.dart` checks layer boundaries, `.claude/registry.md`, and `dart analyze`. Working guide: [.claude/guide.md](.claude/guide.md). Source overview: [lib/README.md](lib/README.md).

## Project

| | |
| --- | --- |
| Student | Vijuksama Hongthongdaeng (640710759) |
| Advisor | Lecturer Apisake Hongwitayakorn |
| Academic year | 2024 |
| Department | Information Technology, Faculty of Science, Silpakorn University |

Thesis document and design materials: `documents/`.

## License

This project is licensed under the **MIT License**.
