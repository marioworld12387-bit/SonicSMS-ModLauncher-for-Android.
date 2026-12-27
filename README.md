# Sonic 1 SMS Recomp Mod Launcher (prototype)

This is a companion Android app project for the uploaded widescreen APK.

## What this first prototype does
- Detects and launches the existing game package `org.libsdl.app`.
- Provides a separate launcher screen and movement-mod toggle menu.
- Saves the seven ability toggles in the app's private `files/mods/test_moveset.json` profile.
- Leaves the original game APK untouched.

## Important current limitation
The uploaded APK contains a native ARM64 SDL2 runner. The toggles currently save configuration only. They do **not** change gameplay yet. The native game engine has to be patched to load this JSON/mod format and implement the actual movement mechanics. A launcher cannot inject new physics into an already-running native game by itself.

## Build
Open this folder in Android Studio (Giraffe or newer), allow Gradle sync, then Build > Build APK(s).
Install the original Sonic APK first, then install this launcher APK.

## Next native-engine step
The inspected game binary identifies itself as `Sonic 1 (SMS) - recompiled` and exposes an SMS/GG runner interface. The next required input for real gameplay mods is the matching native source/recompiler output or a documented engine hook interface. The existing APK remains the untouched backup.


## Build an APK with GitHub Actions (no PC build tools needed)
1. Create a new GitHub repository.
2. Upload **all files and folders inside this project**, including the hidden `.github` folder.
3. Open the repository's **Actions** tab and enable Actions if GitHub asks.
4. Choose **Build Sonic SMS Mod Launcher APK** and press **Run workflow**. A push to `main` also starts a build.
5. Wait for the run to finish successfully.
6. Open that run, scroll to **Artifacts**, and download `SonicSMS-ModLauncher-debug`.
7. Extract the downloaded artifact ZIP. It contains `app-debug.apk`.

The workflow uses Java 17, Gradle 8.9, and GitHub's hosted Ubuntu runner.
