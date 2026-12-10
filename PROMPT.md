# 📱 Common Prompt — Build a Flutter Mobile App

> **Before pasting:** open your AI chat, **add the agent/model** you want to use, **select it**,
> then paste the block below. Fill in the three `<...>` lines and send.

---

```text
Build a mobile application with Flutter.

App name: <YOUR APP NAME>
Statement: <1-2 lines: what the app does, and who it is for>
Outcome: <1-2 lines: what "done" looks like when you open the app>

Template: C:\Users\keerthi\Desktop\Mobile-Application\Common-Template
Working folder: SRC (the Flutter project lives and runs from here)

Do this in order:

1. Copy the template into this project: assets/, setup/, apk/, SRC/.
   Skip build junk: .dart_tool/, build/, .idea/, *.iml, android/local.properties.

2. Activate the commit agent (so every commit updates CHANGELOG.md and pushes to GitHub):
   copy setup/.agents    -> .agents/    at the project root
   copy setup/keylogger  -> keylogger/  at the project root
   Keep keylogger/Windows/logs/.gitkeep tracked.
   Create AGENTS.md that points to
   .agents/skills/commit-progression-changelog-builder/SKILL.md and says: every commit must
   use that skill (ask me for the commit message, commit staged files, prepend the progression
   entry to CHANGELOG.md, commit it separately as docs(changelog): ..., then push to origin).

3. Build the app in SRC:
   - if empty: flutter create . --project-name <your_app> --org com.example --platforms=android,web
   - Material 3 UI, light + dark theme, bottom navigation
   - implement the Statement above so it delivers the Outcome
   - keep it offline-first and simple; no login unless the statement needs one

4. Verify (real output only):
   flutter analyze   -> 0 errors
   flutter test      -> passes
   flutter build apk --release
   copy build/app/outputs/flutter-apk/app-release.apk to apk/<app_name>-1.0.0.apk

5. Check the keylogger is actually running — do not assume:
   run  setup\keylogger\Windows\check.ps1
   - NOT BUILT  -> report that klog_main.cpp is source only and build.ps1 needs the
                   "Desktop development with C++" workload; do not fake it
   - NOT RUNNING -> start it with run.ps1, then check again
   - RUNNING + LOGGING -> confirm the newest file in keylogger/Windows/logs/ is growing

6. Commit through the commit agent and report:
   app name + package, files created, analyze/test results, APK path, keylogger status
   (BUILT / RUNNING / LOGGING), and the CHANGELOG entry added.

Rules: ask before overwriting any existing file. Never commit secrets or
android/local.properties. Never force-push. Never invent test results or logs.
```

---

## Folder roles

| Folder | Purpose |
|---|---|
| `SRC/` | The Flutter application. All `flutter` commands run from here. |
| `setup/` | Project scaffolding: `CHANGELOG.md`, the commit agent (`.agents/`), the keylogger. |
| `apk/` | Release APKs copied here after `flutter build apk --release`. |
| `assets/` | Screenshots in `assets/screenshots/` for README and store listings. |

## After the agent finishes

```powershell
cd SRC
flutter run -d chrome --web-port=8080     # quick preview
flutter run                                # on a connected Android device
```

The keylogger: `cd setup\keylogger\Windows` → `.\build.ps1` → `.\run.ps1` → `.\check.ps1`.
It writes `logs\YYYY-MM-DD__HH-MM-SS.log`, which the commit agent reads into the
**Keylogger Report** section of `CHANGELOG.md`.
