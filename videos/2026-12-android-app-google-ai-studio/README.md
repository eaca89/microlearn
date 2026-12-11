# Google AI Studio: I Built a Real Android App (No Code)

The prompt and the setup steps from the Microlearn video: ▶️ https://youtu.be/fsGogfk_TrA

## The prompt
Paste this into Google AI Studio → Build → "Build an Android app" (Kotlin + Android SDK):

```
Build an Android app for splitting shared expenses between friends or roommates. First the user adds the names of the people in the group. Then they log each expense with a title, an amount in dollars, and who paid it, split equally between everyone. A results screen shows how much each person owes or gets back, and the shortest list of payments to settle up: who pays whom, and how much. Save everything only on the phone so it works without internet. Keep the design simple and clean, with large text and big buttons that are easy to read and tap.
```

Test it by hand: 3 people, one $90 dinner paid by Alex → each share is $30, so Sam and Jordan each pay Alex $30.

## Run it on an emulator (no phone, no Mac)
1. Install Android Studio, open **Device Manager**, create a virtual device (the video uses a Pixel 7) and start it.
2. In AI Studio: **Code → Export → Download as .zip file**.
3. In a terminal, in the folder with the ZIP:
   ```bash
   unzip -q fairsplit.zip -d fairsplit
   cd fairsplit
   chmod +x gradlew
   ./gradlew installDebug        # Windows: gradlew.bat installDebug
   ```
4. **`debug.keystore` not found?** The project looks for the test signing key in its own folder. Copy yours in and build again:
   ```bash
   cp ~/.android/debug.keystore .
   ./gradlew installDebug
   ```
5. **No key at all** (you've never built an Android app)? Make one. Don't run this if `~/.android/debug.keystore` already exists:
   ```bash
   keytool -genkeypair -v -keystore ~/.android/debug.keystore -storepass android -alias androiddebugkey -keypass android -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
   ```

## Phone with a cable instead?
Use AI Studio's **Install** button (top right of the preview): turn on developer mode and USB debugging on the phone, plug it in, then **Install via USB** in Chrome.
