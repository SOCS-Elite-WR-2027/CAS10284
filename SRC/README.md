# SRC/

The Flutter application lives here. All `flutter` commands run from this folder.

```powershell
cd SRC
flutter pub get
flutter run -d chrome --web-port=8080
flutter run            # Android device / emulator
flutter build apk --release
```

## Starting a new project here

If this folder is empty, scaffold the app in place:

```powershell
flutter create . --project-name <your_app> --org com.example --platforms=android,web
```

## Reference app

`communitylink/` is the sample app the template was built from — a complete offline-first
Flutter app (Material 3, `provider`, SQLite + `sqflite_common_ffi_web`, four screens, tests).
Use it as a working example, or delete it when you start your own project in this folder.

Do not commit `build/`, `.dart_tool/`, `.idea/` or `android/local.properties` — they are
machine-specific or generated.
