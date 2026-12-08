# Bluebratz Expenses (Android)

Native Android app built with Kotlin, Jetpack Compose, Room, and DataStore.

## Building the APK from this ZIP

### Option 1: Direct APK in Google AI Studio (Easiest)
Use the **Settings menu** in Google AI Studio to generate and download the APK directly without installing Android Studio.

### Option 2: Build locally with Android Studio
1. Unzip the project folder and open it in **Android Studio** (JDK 11+ and Android SDK 36 installed).
2. If `debug.keystore` is not in the project root, create it once from `debug.keystore.base64`:
   - **macOS / Linux:** `base64 -d debug.keystore.base64 > debug.keystore`
   - **Windows (PowerShell):** `[IO.File]::WriteAllBytes("debug.keystore", [Convert]::FromBase64String((Get-Content debug.keystore.base64 -Raw)))`
3. Let Gradle sync, then choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. The APK will be created at `app/build/outputs/apk/debug/app-debug.apk`.

### Option 3: Build from the command line
1. Decode `debug.keystore` using the command above (only needed once).
2. Run:
   ```bash
   ./gradlew assembleDebug
   ```
3. Find the installable APK at `app/build/outputs/apk/debug/app-debug.apk`.

### Release APK
For a release build, provide your upload keystore via environment variables (`KEYSTORE_PATH`, `STORE_PASSWORD`, `KEY_PASSWORD`) and run `./gradlew assembleRelease`.
