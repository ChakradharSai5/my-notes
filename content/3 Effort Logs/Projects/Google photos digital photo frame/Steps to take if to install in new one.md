# Android Digital Photo Frame: ADB, Android Studio & FrameTest Setup Guide

## 1. What you need

On your Windows computer:

- Android Studio installed.
    
- Android SDK Platform Tools (ADB).
    
- A USB data cable.
    
- The original FrameTest Android project.
    
- Your existing Android debug signing key.
    
- The latest FrameTest APK, if you only want to install the app.
    

Your ADB tools are currently located at:

`C:\platform-tools`

Your current FrameTest package name is:

`com.codex.frametest`

Minimum Android requirement: Android 9 (API 28).

## 2. Before buying a new digital photo frame

Check these requirements with the seller:

1. Does it run full Android rather than a restricted proprietary operating system?
    
2. Can I enable Developer Options?
    
3. Does it support USB debugging?
    
4. Does its USB port support data transfer?
    
5. Can it install third-party APK files?
    
6. Which Android version and processor architecture does it use?
    

Android 9 or newer is required for the current FrameTest build.

A frame can run Android and still block ADB access or APK installation. Confirm these capabilities before purchasing.

## 3. Enable Developer Options on the new frame

On the new frame:

1. Open Settings.
    
2. Open About Device or About Tablet.
    
3. Find Build Number.
    
4. Tap Build Number seven times.
    
5. Return to Settings.
    
6. Open Developer Options.
    
7. Enable USB Debugging.
    

The menu names can vary by manufacturer.

## 4. Connect the frame to Windows

1. Switch on the digital photo frame.
    
2. Connect it to the computer using a USB data cable.
    
3. Open PowerShell.
    
4. Enter:
    

`cd C:\platform-tools`

5. Start ADB:
    

`.\adb start-server`

6. Detect the connected frame:
    

`.\adb devices`

The device should appear with the status:

`device`

If it says `unauthorized`, unlock the frame and accept the USB debugging authorization prompt.

If nothing appears, try another data cable, USB port or the manufacturer's Windows USB driver.

## 5. Identify the new frame

Run these commands individually:

Android version:

`.\adb shell getprop ro.build.version.release`

Android SDK/API level:

`.\adb shell getprop ro.build.version.sdk`

Processor architecture:

`.\adb shell getprop ro.product.cpu.abi`

Device model:

`.\adb shell getprop ro.product.model`

Screen resolution:

`.\adb shell wm size`

Screen density:

`.\adb shell wm density`

Available internal storage:

`.\adb shell df -h /data`

Save these details before installing anything.

The Android SDK level must be at least 28 for the current FrameTest build.

## 6. Install FrameTest on a new frame

If you only want to install the existing application:

1. Copy the latest FrameTest APK into `C:\platform-tools`.
    
2. Rename it to `frametest.apk`.
    
3. Run:
    

`.\adb install frametest.apk`

If the application is already installed and you want to update it:

`.\adb install -r frametest.apk`

The `-r` option replaces the installed APK while retaining application data, provided the package name and signing identity are compatible.

Check the installed version:

`.\adb shell dumpsys package com.codex.frametest`

You can also filter the output:

`.\adb shell dumpsys package com.codex.frametest | findstr /i "versionName versionCode"`

## 7. Open and run the app through Android Studio

When you want to modify the application:

1. Open Android Studio.
    
2. Select File → Open.
    
3. Select the FrameTest project folder containing `settings.gradle`.
    
4. Allow Gradle to sync.
    
5. Connect your Android frame through USB.
    
6. Check the device selector in the Android Studio toolbar.
    
7. Select your connected frame.
    
8. Select the app run configuration.
    
9. Click the green Run button.
    

Android Studio will build the application and deploy it to the selected frame.

To generate a standalone APK instead:

Build → Generate Bundle(s) / APK(s) → Generate APK(s).

The debug APK is normally generated at:

`app\build\outputs\apk\debug\app-debug.apk`

## 8. Very important: Preserve your signing key

Your existing debug signing key is located at:

`%USERPROFILE%\.android\debug.keystore`

Its alias is:

`androiddebugkey`

Your current signing certificate SHA-256 is:

`6546be38eaacc82540e8e78bdd45d67a4526c3c9d6cdba7657abef6713d37d6a`

Keep a secure backup of the original `debug.keystore`.

Do not delete it, regenerate it or upload it to anyone.

Future updates to an existing FrameTest installation must use the same signing identity. Otherwise Android may reject the update with `INSTALL_FAILED_UPDATE_INCOMPATIBLE`.

Also increase the version code whenever creating a new update.

## 9. Connect over Wi-Fi instead of USB

On Android 11 or newer, wireless debugging may be available.

1. Connect your computer and frame to the same Wi-Fi network.
    
2. Open Developer Options on the frame.
    
3. Enable Wireless Debugging.
    
4. Select Pair Device with Pairing Code.
    
5. Note the displayed IP address, pairing port and code.
    
6. On Windows, run:
    

`.\adb pair IP_ADDRESS:PAIRING_PORT`

7. Enter the displayed pairing code.
    
8. Use the connection IP address and port shown by the device:
    

`.\adb connect IP_ADDRESS:CONNECTION_PORT`

9. Verify:
    

`.\adb devices`

Wireless debugging availability varies by Android version and manufacturer. Use USB if it isn't available.

## 10. Useful ADB commands for future projects

List connected Android devices:

`.\adb devices`

View device information:

`.\adb shell getprop`

Check available storage:

`.\adb shell df -h /data`

Install an application:

`.\adb install app.apk`

Update an installed application:

`.\adb install -r app.apk`

Copy a file from Android to Windows:

`.\adb pull /sdcard/Pictures/photo.jpg`

Copy a file from Windows to Android:

`.\adb push photo.jpg /sdcard/Download/`

View Android diagnostic logs:

`.\adb logcat`

Restart the Android frame:

`.\adb reboot`

Use system-modifying commands carefully. Do not disable system applications, uninstall manufacturer components or modify system partitions unless you fully understand the recovery process.

## 11. After installing FrameTest on a different frame

Test these features individually:

- Application opens successfully.
    
- Wi-Fi connection works.
    
- Google Photos album can be synchronised.
    
- One-photo full-size download test succeeds.
    
- Portrait and landscape orientation are correct.
    
- Shuffle works.
    
- Slideshow transitions work.
    
- Storage dashboard shows correct values.
    
- Automatic 30-second startup works.
    
- Frameo integration works, if supported.
    
- The slideshow starts again after a complete device restart.
    

Manufacturer-specific startup restrictions may require additional settings for automatic application launch.

Remember that app-private photos and preferences on your original frame are not automatically transferred to a second frame. The new frame starts with its own app data.

## 12. Security when finished

When you finish debugging:

1. Disconnect the USB cable.
    
2. Turn off USB debugging if you no longer need it.
    
3. Turn off Wireless Debugging if enabled.
    
4. Keep your signing key in a secure backup location.
    

Do not leave debugging enabled on an unfamiliar or untrusted network.

## 13. Official Android references

Android Debug Bridge:  
[https://developer.android.com/tools/adb](https://developer.android.com/tools/adb)

Run apps on hardware devices:  
[https://developer.android.com/studio/run/device](https://developer.android.com/studio/run/device)

Android Studio build and run:  
[https://developer.android.com/studio/run](https://developer.android.com/studio/run)

Android application compatibility:  
[https://developer.android.com/guide/practices/compatibility](https://developer.android.com/guide/practices/compatibility)

---

**My reusable workflow:**

Buy Android frame → Check Android version → Enable ADB → Connect Windows → Inspect hardware → Install FrameTest → Test features → Configure startup.

Keep the original FrameTest source project, APK backups and signing key together safely. This will make future frame migrations and app development much easier.