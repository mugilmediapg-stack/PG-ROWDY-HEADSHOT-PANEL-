# PG ROWDY HEADSHOT PANEL

Flutter source for a safe sensitivity-settings companion app.

## Build an Android APK locally
1. Install Flutter SDK and Android Studio (including Android SDK).
2. Extract this project and open a terminal in the project folder.
3. Run:
   - `flutter create --platforms=android --project-name=pg_rowdy_headshot_panel .`
   - `flutter pub get`
   - `flutter build apk --release`
4. APK output: `build/app/outputs/flutter-apk/app-release.apk`

## Build using GitHub Actions
1. Create a GitHub repository and upload these project files.
2. Push the files to the `main` branch.
3. Open the repository's **Actions** tab and run **Build Android APK** (or wait for the push build).
4. Download `pg-rowdy-headshot-panel-apk` from the completed workflow's Artifacts section.

This app stores/displays suggested sensitivity values only. It does not connect to or modify Free Fire, automate aiming, inject code, bypass anti-cheat, or guarantee headshots.
