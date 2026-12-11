---
title: FrameTest Android Photo Frame - Architecture & Bootstrap Notes
aliases:
  - FrameTest Architecture
  - Android Photo Frame Project
  - FrameTest Bootstrap
project: FrameTest
type: technical-reference
status: user-tested-working
current-version: 17.0
package: com.codex.frametest
min-android-api: 28
tags:
  - android
  - android-studio
  - adb
  - digital-photo-frame
  - google-photos
  - java
  - obsidian
  - bootstrap
created: 2026-12-10
---

# FrameTest Android Photo Frame - Architecture & Bootstrap Notes

> [!summary] Current project state
> **Current working release: FrameTest v17.0**  
> Package: `com.codex.frametest`  
> The user confirmed v17 worked correctly on the existing DPF1405iM frame.  
> This note records the architecture, device environment, build/install process, known limitations, and a ready-to-paste bootstrap prompt for future work.

> [!important] Source of truth
> For future code changes, start from the **FrameTest v17 source project/archive**, not the older original WebView-based project and not a decompiled APK. The v17 source has these Java files:
> - `MainActivity.java`
> - `BootChoiceActivity.java`
> - `BootReceiver.java`
> - `GooglePhotosAlbumFetcher.java`
> - `StorageQualityActivity.java`
>
> The recovered pre-native-fetcher project is also preserved in the historical Codex workspace (see [[#Original source recovery location]]), but it is not the preferred baseline for new development.

---

## 1. Project overview

FrameTest is a native Android photo slideshow app built for an Android-based digital photo frame. It retrieves photos from a **public Google Photos shared album**, saves them inside the app's private storage, and displays the saved local copies as a full-screen slideshow.

The architecture intentionally avoids using Android WebView for album retrieval. The app fetches the public album page and its pagination data with native HTTPS requests, downloads image files with `HttpURLConnection`, then displays local JPEGs.

### Core goals

- Run unattended after the frame boots.
- Offer a way to open the normal frame launcher/Frameo instead.
- Automatically start the saved-photo slideshow if nobody makes a selection.
- Synchronise a public Google Photos shared album.
- Keep downloaded photos locally so playback does not depend on a live network request for every slide.
- Support portrait and landscape display.
- Support sequential and shuffled playback.
- Expose storage and image-quality diagnostics.
- Permit changing the public album URL without rebuilding the APK.
- Preserve saved photos and settings during same-signature in-place app updates.

### Current release facts

| Item | Current value |
|---|---|
| App name | Photo Slideshow / FrameTest |
| Package / application ID | `com.codex.frametest` |
| Namespace | `com.codex.frametest` |
| Current version name | `17.0` |
| Current version code | `17` |
| Minimum SDK | `28` (Android 9) |
| Target SDK | `28` |
| Compile SDK in source | `37` |
| Android Gradle Plugin in root build | `9.5.1` |
| Language | Java |
| UI approach | Native Android views created in Java (no XML layout files in supplied v17 source) |
| Network | `HttpURLConnection` over HTTPS |
| Storage | App-private internal files directory |

---

## 2. High-level architecture

```mermaid
flowchart TD
    A[Android boot completed] --> B[BootReceiver]
    B --> C[BootChoiceActivity]
    C -->|User chooses slideshow or 30s expires| D[MainActivity]
    C -->|User chooses Frameo / Home| E[Device HOME launcher]
    D --> F[Slideshow home menu]
    F -->|Sync album| G[GooglePhotosAlbumFetcher]
    F -->|Start saved photos or 30s expires| J[Local slideshow]
    G --> H[Photo IDs, image URLs and metadata]
    H --> I[DownloadTask: HttpURLConnection]
    I --> K[App-private album folder]
    K --> J
    J -->|Manual Sync now / periodic check| G
    F --> L[StorageQualityActivity]
    L --> M[Storage report and quality test]
```

### Component responsibilities

| Component | Responsibility |
|---|---|
| `BootReceiver` | Receives `BOOT_COMPLETED` and launches `BootChoiceActivity`. |
| `BootChoiceActivity` | Offers the slideshow or device HOME/Frameo route; defaults to the slideshow after 30 seconds. |
| `MainActivity` | Main menu, album-link editor, sync orchestration, download orchestration, slideshow playback and controls. |
| `GooglePhotosAlbumFetcher` | Retrieves public shared-album page data and pagination using native HTTPS requests; returns photo metadata and image URLs. |
| `DownloadTask` (inner class of `MainActivity`) | Downloads new image files, reuses existing files, handles progress, and removes stale files only after a complete sync. |
| `ImageTask` (inner class of `MainActivity`) | Decodes local image files off the UI thread, downsamples for display and applies EXIF rotation. |
| `StorageQualityActivity` | Read-only storage/photo report, quality selection for future downloads, and one-photo temporary quality test. |

### Technology and dependencies

- Android SDK / Java framework APIs.
- `org.json` for JSON parsing.
- `HttpURLConnection` for HTTPS.
- `AsyncTask` with `THREAD_POOL_EXECUTOR` for background album fetch, download, image decode, and storage work.
- `Handler` / `Runnable` for slide timing, delayed startup and periodic sync.
- `StatFs` for `/data` capacity reporting.
- `BitmapFactory` for image dimension inspection and decoding.
- `ExifInterface` from the Android platform namespace used by the source (`android.media.ExifInterface`).
- The supplied v17 source has no external Gradle dependency declarations in `app/build.gradle`.

> [!note] Gradle wrapper
> The supplied v17 ZIP contains `build.gradle`, `settings.gradle`, `gradle.properties` and `app/build.gradle`, but no `gradlew` / `gradlew.bat` wrapper files. The established workflow is to open the project in Android Studio and let Android Studio perform Gradle sync/build.

---

## 3. Boot and automatic-start behaviour

There are **two separate 30-second timers**.

### Stage 1: device boot chooser

1. `BootReceiver` listens for `android.intent.action.BOOT_COMPLETED`.
2. It starts `BootChoiceActivity` with `NEW_TASK` and `CLEAR_TOP` flags.
3. The user sees two choices:
   - Start photo slideshow.
   - Open Frameo / device HOME.
4. If no choice is made within 30 seconds, `BootChoiceActivity` launches `MainActivity`.
5. Choosing either option cancels the timer.

The Frameo/HOME option is implemented using `Intent.ACTION_MAIN` plus `Intent.CATEGORY_HOME`; it does not hard-code a Frameo package name.

### Stage 2: slideshow home-menu auto-start

1. `MainActivity` loads the current local photos and shows the home menu.
2. A second 30-second inactivity timer starts.
3. If no option is selected and at least one saved photo exists, it applies the visible menu choices and starts the slideshow.
4. If there are no saved photos, it does **not** start an empty slideshow. It leaves the menu visible and tells the user to sync the album.
5. Touching the settings spinners resets the inactivity timer. Leaving and returning to the home screen also reschedules it.

### Boot/runtime caveat on other frames

The receiver and timers are in the app, but some manufacturers impose their own auto-start/background-launch rules. On a different frame, test a real cold boot. If the device blocks app launch after boot, check its manufacturer-specific Auto-start / Background launch / Battery optimisation settings. Do not assume all Android frames behave identically.

---

## 4. Main menu and slideshow behaviour

### Home-menu controls

- Google Photos album link (tap to edit).
- Slide duration: `5`, `10`, `15`, `30`, or `60` seconds.
- Photo order: `Sequential` or `Random (shuffled)`.
- Orientation: `Portrait (default)` or `Landscape`.
- `Download album and start` when there are no saved photos, otherwise `Sync album and start`.
- `Start saved photos` (disabled when the album folder has no saved photos).
- `Storage & Photo Quality`.

### Defaults in v17

| Setting | Default | Persistence |
|---|---|---|
| Slide duration | 15 seconds | Set in the activity instance; source does not save this value in SharedPreferences. |
| Photo order | Random / shuffled | `randomOrder=true` default in `MainActivity`; manual Sequential selection is available for the current activity session and is not saved in SharedPreferences. |
| Orientation | Portrait | Stored in `FrameTestSettings` preference `portrait_mode`; default is `true`. |
| Download quality | Standard if not previously saved; current user device was set to `=d` during the quality test | Stored in `FrameTestSettings` preference `download_quality`. |
| Home-menu auto-start | 30 seconds | Constant in source; not user-configurable in current v17. |
| Boot chooser auto-start | 30 seconds | Constant in `BootChoiceActivity`; not user-configurable in current v17. |

### Playback controls

The playback bar includes:

- Previous
- Pause / Play
- Next
- Sync now
- Done

Tapping the displayed photo toggles visibility of the controls. Playback uses immersive full-screen UI. The image view uses `FIT_CENTER` to preserve image aspect ratio rather than crop the photo.

### Loading transition behaviour

The centred `Loading` / `Loading photo…` message was removed in v16. During normal transitions, the message view is hidden and the currently displayed image remains on screen while the next local image is decoded asynchronously. If decoding fails, the app can display `Could not load photo`.

### Image decode/display path

- `ImageTask` decodes from the local JPEG file on a worker thread.
- It first reads image bounds with `BitmapFactory.Options.inJustDecodeBounds`.
- It selects `inSampleSize` to limit decode memory; the source's sampling loop targets roughly 1920 × 1080 dimensions.
- It uses `Bitmap.Config.RGB_565` to reduce memory consumption.
- It reads EXIF orientation and rotates the decoded bitmap where necessary.
- It posts the bitmap to the `ImageView` only if that task still corresponds to the currently selected slide.

> [!important] Full-size file is not the same as full-size in-memory decode
> Selecting the `=d` download request may save a large/full-dimension image file, but `ImageTask` still downsamples the bitmap for slideshow display to control RAM use. The actual panel resolution also limits visible detail. Do not remove the decode sampling logic casually on a low-memory Android 9 frame.

---

## 5. Google Photos album retrieval architecture

### From v14 onward: native fetch, no WebView album scanner

`GooglePhotosAlbumFetcher.fetch(sharedAlbumUrl, progressListener)` is the native album retrieval entry point.

1. Validate that the supplied album URL is HTTPS and its host is either:
   - `photos.app.goo.gl`
   - `photos.google.com`
2. Make an HTTPS GET request for the public shared-album page.
3. Follow a limited number of redirects, validating redirect URLs against the allowed album hosts.
4. Extract Google's embedded `AF_initDataCallback(...)` payload from the page HTML.
5. Parse the embedded JSON to obtain photo IDs, image URLs, dimensions, and video metadata.
6. Validate photo image URLs. The current parser accepts HTTPS URLs from `lh3.googleusercontent.com`.
7. If a next-page token exists, make the Google Photos `batchexecute` pagination request using RPC identifier `snAcKc`.
8. Deduplicate items by photo ID and report page progress.
9. Stop when there are no further pages or the configured safety limit is reached.

### Fetcher safety limits in v17 source

| Limit | Value |
|---|---:|
| Connect timeout | 20 seconds |
| Read timeout | 30 seconds |
| Redirect limit | 5 |
| Attempts | Up to 4 |
| Response body limit | 24 MiB |
| Pagination safety limit | 100 pages |
| Retry conditions | IO failures and HTTP 408, 429, or 5xx (with bounded backoff / Retry-After handling) |

### Important Google Photos caveat

> [!warning] Undocumented interface
> This app uses Google's **undocumented public shared-album webpage data and pagination protocol**. Relevant implementation markers include `AF_initDataCallback`, RPC ID `snAcKc`, and the `photos.google.com/u/0/_/PhotosUi/data/batchexecute` endpoint. Google can change this page format or RPC at any time. The app does not use the official Google Photos Picker / Library / Ambient API in this implementation.
>
> The app is intended for **public shared-album links**. It does not implement Google account sign-in, OAuth, or access-control bypass.

### Album URL editor

- The current URL is displayed on the home menu; tap it to edit.
- Accepted URLs must use HTTPS and one of the hosts `photos.app.goo.gl` or `photos.google.com`.
- The updated link is saved for the next sync and the quality test.
- Saving a new link does not immediately alter saved local photos or start a sync.
- Do not embed a private/shareable album URL in a public Git repository or public Obsidian vault. This note intentionally does not reproduce the configured URL.

---

## 6. Download pipeline and local photo lifecycle

### Download pipeline

```mermaid
sequenceDiagram
    participant UI as MainActivity
    participant Fetcher as GooglePhotosAlbumFetcher
    participant Google as Google Photos public page
    participant Downloader as DownloadTask
    participant Disk as App-private album folder
    UI->>Fetcher: fetch(saved shared album URL)
    Fetcher->>Google: HTTPS GET + pagination
    Google-->>Fetcher: Photo IDs, URLs, dimensions, metadata
    Fetcher-->>UI: List<Photo>
    UI->>Downloader: ID + image URL entries
    loop Each album item
        Downloader->>Disk: Check {photoId}.jpg
        alt File already exists and is non-empty
            Disk-->>Downloader: Reuse saved file (no redownload)
        else New photo
            Downloader->>Google: HTTPS GET requested rendition
            Google-->>Downloader: JPEG bytes
            Downloader->>Disk: Save {photoId}.jpg
        end
    end
    opt Entire sync completed successfully
        Downloader->>Disk: Remove files no longer in album
    end
    Downloader-->>UI: Result and photo count
```

### Local file naming and active directory

- Files are stored in the app-private `files` directory.
- The active album directory is resolved from SharedPreferences file `MainActivity`, key `active`.
- If that preference is empty, v17 falls back to `getFilesDir()/album`.
- The current frame was observed using `files/album-1794631859559`; its preference file contained `active=album-1794631859559`.
- That timestamped folder name is an existing device preference carried forward from the older installation. The supplied v17 code reads the `active` preference; it does not generate that timestamped folder name itself.
- A typical current-device path is `/data/data/com.codex.frametest/files/album-1794631859559/`.
- This directory is app-private, not the public DCIM/Pictures directory.

### Reuse, naming, and cleanup behaviour

- New image filenames are based on the Google album photo ID: `{photoId}.jpg`.
- The downloader recognises the older hash-based filename and attempts to rename it to the photo-ID filename.
- Existing non-empty files are reused; the downloader does not automatically redownload every photo on every sync.
- This is why changing download quality affects **newly downloaded photos only**. Existing saved files are not silently replaced.
- A set of expected filenames is tracked during sync.
- Stale files are removed only when the download pass is considered complete. If errors occur, cleanup is skipped so that the previous collection is retained rather than aggressively deleting files after a partial sync.
- If a sync fails before finding/downloading usable photos, the app reports the problem and preserves the saved collection.

### Automatic and manual sync

- `Sync now` is available in the playback controls.
- While the slideshow is running, a periodic sync is scheduled every 30 minutes (`CHECK_EVERY`).
- A successful sync while playback is active refreshes the current photo list.

---

## 7. Download quality and Storage & Photo Quality screen

### Quality modes

`MainActivity.buildImageUrl(rawUrl, quality)` applies one of three URL suffixes after removing prior query/size suffix data:

| Stored `download_quality` | UI label | Requested suffix |
|---:|---|---|
| `0` | Standard · up to 1920 × 1080 | `=w1920-h1080` |
| `1` | High · up to 2560 × 1440 | `=w2560-h1440` |
| `2` | Download request · best available (=d) | `=d` |

`download_quality` is stored in `FrameTestSettings` SharedPreferences. If no value exists, the source defaults to `0` (Standard). The user's device was later configured to the `=d` / Best available setting through the dashboard.

> [!warning] Do not promise camera-original bytes
> The `=d` request is treated in the app as the best-available download request. A successful sample on the current frame returned the same reported pixel dimensions as the album metadata, but this does not prove that every album photo is byte-for-byte the camera original or that all EXIF/metadata are retained.

### One-photo quality test

`StorageQualityActivity`:

1. Fetches the album through `GooglePhotosAlbumFetcher`.
2. Selects one still photo sample.
3. Builds the requested image URL for the selected quality.
4. Downloads to a temporary file in app cache (`frametest-quality-check.tmp`).
5. Enforces a 64 MiB safety cap for that temporary download.
6. Reads actual decoded pixel dimensions and byte count.
7. Deletes the temporary test file in `finally`, including failure paths.
8. Does not replace or add the test sample to the saved album.

### Storage dashboard measurements

The screen reports:

- Active album JPG count.
- Sum of JPEG file lengths in the active album folder.
- Average and largest JPEG file size.
- Measured dimensions for individual JPG files (up to 50 rows, largest first).
- Largest measured pixel dimensions.
- Recursive private app-data directory size (estimate by file lengths).
- `/data` total and available storage using `StatFs`.
- Current saved download-quality setting.

Album file-length totals may differ slightly from shell `du` due to filesystem allocation/metadata overhead. `/data` is shared by Android apps, not exclusive to FrameTest.

### Historical measurements on the current frame

These are **a snapshot from the user's tests in November 2026**, not live/current values:

| Measurement | Observed snapshot |
|---|---:|
| Device `/data` partition size | about 12 GB |
| `/data` used | about 776 MB |
| `/data` available | about 11 GB |
| `/data` use | about 7% |
| App-private data via `du` | 35,969 KB (about 35.1 MiB) |
| Active album folder via `du` | 6,448 KB (about 6.3 MiB) |
| Saved JPG count | 38 |
| Sum of listed JPG file bytes | about 6.21 MiB |

One quality test showed:

| Test | Album metadata | Returned image | Size |
|---|---:|---:|---:|
| High (`=w2560-h1440`) | 2775 × 4032 | 991 × 1440 | 257.8 KiB |
| Best available (`=d`) | 2775 × 4032 | 2775 × 4032 | 4.87 MiB |

This was one sample photo on the existing album. Results can vary by photo and by Google's serving behaviour.

---

## 8. SharedPreferences / app state map

| Preference file | Key | Purpose | Default / note |
|---|---|---|---|
| `MainActivity` | `active` | Name of active album folder under `files/` | Empty falls back to `files/album`; current device had `album-1794631859559`. |
| `FrameTestSettings` | `shared_album_url` | Public Google Photos shared-album URL | A default URL is embedded in source; this note deliberately omits the actual link. |
| `FrameTestSettings` | `portrait_mode` | Default slideshow orientation | `true` (Portrait) when absent; saved when menu choice is applied. |
| `FrameTestSettings` | `download_quality` | Future download rendition request | `0` (Standard) when absent; `1` High; `2` Best available (`=d`). |

Other menu state:

- `seconds` is initialised to 15 seconds in the `MainActivity` instance and the spinner is set to 15 seconds. The supplied source does not save this selection in SharedPreferences.
- `randomOrder` is initialised to `true` in v17. The supplied source does not save the order selection in SharedPreferences. A manual Sequential choice is available in the current activity session; a fresh MainActivity starts with Shuffle again.
- Auto-start delays are constants, not persisted settings.

---

## 9. Current device profile

The current tested photo frame was identified as:

| Property | Observed value |
|---|---|
| Manufacturer/model string | `DPF1405iM` |
| Android release | `9` |
| Android SDK | `28` |
| CPU ABI | `armeabi-v7a` (32-bit ARM) |
| Security patch | `2020-09-05` |
| Time zone | `Asia/Kolkata` |
| Device data partition | about 12 GB |
| Current system WebView package | `com.google.android.webview` |
| System WebView version observed | `125.0.6422.3` |
| System WebView APK path | `/system/app/webviewzh/webviewzh.apk` |
| Frameo package observed in dexopt diagnostics | `net.frameo.frame` |

The ADB serial observed during diagnostics is device-specific and intentionally not recorded here.

### Original WebView failure and why we stopped modifying it

The original version 13 architecture depended on Android WebView to open the Google Photos shared album. The device log showed a WebView crash with:

`NoClassDefFoundError: androidx.window.extensions.core.util.function.Consumer`

The system WebView was installed under `/system/app/webviewzh/webviewzh.apk` as `com.google.android.webview`, version `125.0.6422.3`. The frame had no second valid WebView provider available.

A Google WebView 138 APK was checked for Android 9 / ARM32 but was rejected by Android with:

`INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package com.google.android.webview signatures do not match previously installed version`

The manufacturer/system WebView signing certificate and downloaded Google WebView signing certificate were different. No system WebView replacement was performed.

**Decision:** v14 replaced the album-reading WebView path with native HTTPS fetching. FrameTest v17 source contains no direct `android.webkit` / WebView code. Do not uninstall, disable, overwrite or bypass signature protection for the frame's manufacturer WebView. Frameo and the system browser component should remain untouched.

### TLS/certificate validation note

The device once displayed `Chain validation failed` during an initial native album-read attempt. The device clock was correct (November 16, 2026; auto time enabled; `Asia/Kolkata`). Its security patch was old (`2020-09-05`), making its root CA store a possible factor, but the root cause was not conclusively proven. The user then selected **Start saved photos**, entered playback and tapped **Sync now**; the current album synchronised successfully. Do not disable TLS verification or install arbitrary certificates as a workaround.

---

## 10. Version history

| Version | Main change | User/device status |
|---|---|---|
| v13.0 | Original app; Google Photos webpage read via WebView; native download and slideshow existed. | Installed on the device; Google Photos read path crashed in the manufacturer's WebView. |
| v14.0 | Replaced WebView album scanning with native `GooglePhotosAlbumFetcher` and HTTPS requests. | Installed successfully; user confirmed album synchronisation worked through saved photos → Sync now. |
| v15.0 | Added Storage & Photo Quality dashboard, three quality request modes, one-photo temporary test. | Built/installed by user; dashboard and quality tests inspected on device. |
| v16.0 | Removed centered photo-loading message; 30-second startup chooser auto-start; second 30-second saved-photo auto-start; Portrait default; editable Google Photos album URL. | User reported v16 behaved as expected. |
| v17.0 | Changed default slideshow order from Sequential to Random (shuffled); retained manual Sequential option. | User confirmed: “it worked perfect.” Current working baseline. |

### Versioning rule for all future updates

- Keep `applicationId 'com.codex.frametest'` unchanged.
- Increase `versionCode` for every new APK: v18 = 18, v19 = 19, etc.
- Update `versionName` accordingly.
- Sign with the same debug keystore when updating an existing installation.
- Verify the APK before installing.

---

## 11. Windows development environment

### Known local paths

| Tool/item | Path observed |
|---|---|
| ADB executable | `C:\platform-tools\adb.exe` |
| Android SDK | `%LOCALAPPDATA%\Android\Sdk` |
| Android SDK Build Tools used | `%LOCALAPPDATA%\Android\Sdk\build-tools\36.0.0` |
| Android Studio Java runtime | `C:\Program Files\Android\Android Studio\jbr` |
| Debug signing key | `%USERPROFILE%\.android\debug.keystore` |
| Debug key alias | `androiddebugkey` |

The original source project was recovered from this Codex workspace:

`C:\Users\chakr\Documents\Codex\2026-11-14\referenced-chatgpt-conversation-this-is-an\work\FrameTest`

That is the recovered earlier source project. For future changes, prefer the latest v17 source archive/project, since v14 onward moved to the native album fetcher and v15-v17 added later features.

### Open and build in Android Studio

1. Extract the latest FrameTest source archive into a **new versioned folder**, e.g. `C:\platform-tools\FrameTest-v17` or `FrameTest-v18`.
2. Do not overwrite the previous working source folder.
3. Open the folder containing `settings.gradle` using Android Studio → File → Open.
4. Let Gradle sync complete.
5. Select the app run configuration and connected device to debug/deploy directly, or use the Build menu to generate a debug APK.
6. APK output path:

`app\build\outputs\apk\debug\app-debug.apk`

Android Studio labels can vary: `Build → Build Bundle(s) / APK(s) → Build APK(s)` or `Build → Generate Bundle(s) / APK(s) → Generate APK(s)`.

### PowerShell: ADB commands

PowerShell does not automatically run an executable from the current directory. Use `.\adb` (not bare `adb`) when the current directory is `C:\platform-tools`.

```powershell
cd C:\platform-tools
.\adb start-server
.\adb devices
```

Inspect the connected frame:

```powershell
.\adb shell getprop ro.product.model
.\adb shell getprop ro.build.version.release
.\adb shell getprop ro.build.version.sdk
.\adb shell getprop ro.product.cpu.abi
.\adb shell getprop ro.build.version.security_patch
.\adb shell wm size
.\adb shell df -h /data
```

Inspect installed FrameTest version:

```powershell
.\adb shell dumpsys package com.codex.frametest | findstr /i "versionName versionCode"
```

Install a new APK on a device with no previous FrameTest installation:

```powershell
.\adb install app-debug.apk
```

Update an existing matching-signature install without uninstalling:

```powershell
.\adb install -r app-debug.apk
```

> [!danger] Do not uninstall to fix a signature problem if app data matters
> `adb install -r` requires the same package ID and compatible signing identity. If the signer differs, Android may report `INSTALL_FAILED_UPDATE_INCOMPATIBLE`. Do not casually uninstall or clear data: the app's photo folder and preferences are private app data and may be lost. Restore the correct key/build instead.

### PowerShell: configure Java for APK verification

Run once per new PowerShell window:

```powershell
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
$env:Path = "$env:JAVA_HOME\bin;$env:Path"
java -version
```

### Verify package metadata, checksum and signer before installation

Set the filename to the APK being checked:

```powershell
$apk = ".\app-debug.apk"

certutil -hashfile $apk SHA256

& "$env:LOCALAPPDATA\Android\Sdk\build-tools\36.0.0\aapt.exe" dump badging $apk |
    Select-String "package:|sdkVersion|targetSdkVersion"

& "$env:LOCALAPPDATA\Android\Sdk\build-tools\36.0.0\apksigner.bat" `
    verify --verbose --print-certs $apk
```

Check:

- Package is `com.codex.frametest`.
- Version code is higher than the currently installed version.
- Version name is the intended version.
- `apksigner` prints `Verifies` and `Verified using v2 scheme: true` (the builds observed here used v2 signing).
- Signer certificate fingerprint matches the known certificate below.

After installation, verify:

```powershell
.\adb shell dumpsys package com.codex.frametest | findstr /i "versionName versionCode"
```

---

## 12. Signing identity and backup rules

The user's existing Windows debug keystore was found at:

`%USERPROFILE%\.android\debug.keystore`

The key alias is `androiddebugkey`.

Known signing certificate:

| Digest | Value |
|---|---|
| SHA-256 | `6546be38eaacc82540e8e78bdd45d67a4526c3c9d6cdba7657abef6713d37d6a` |
| SHA-1 | `b5e7d8401f129112440aaab22c96f8aededee1cd` |
| Key | RSA, 2048-bit |

> [!danger] Private signing key
> - Back up `debug.keystore` securely.
> - Never upload or paste the keystore into a chat, Git repository, or public Obsidian vault.
> - Never regenerate it if you need to update an app already installed with this key.
> - Keep a private backup in a secure location separate from the project archive.
> - This note records the public certificate fingerprint only, not the private key.

`allowBackup="false"` is set in the manifest. Android's normal app backup/restore should therefore not be relied on to migrate FrameTest private data automatically.

---

## 13. New-frame / hardware migration checklist

The same APK may work on another Android photo frame, but Android version alone does not guarantee compatibility. Check each item.

### Before purchase

- [ ] Runs full Android, not a locked proprietary display OS.
- [ ] Android API level is 28 or higher.
- [ ] Can enable Developer Options.
- [ ] USB debugging / ADB is available.
- [ ] USB port supports data, not just charging.
- [ ] Third-party APK installation is allowed.
- [ ] Wi-Fi works and the frame can reach Google Photos HTTPS endpoints.
- [ ] Manufacturer permits apps to auto-start after boot, or offers an Auto-start setting.
- [ ] Screen orientation and resolution suit the intended slideshow.
- [ ] Sufficient internal storage and RAM for full-size image files.

### First connection to a new frame

1. Enable Developer Options (usually tap Build number repeatedly in About device).
2. Enable USB debugging.
3. Connect the data cable.
4. Run `.\adb devices`.
5. Accept the RSA debugging prompt on the frame; the state should become `device`, not `unauthorized`.
6. Capture Android version, API, model, ABI, screen size and `/data` capacity with the commands above.
7. Install FrameTest using the correct APK and signing workflow.
8. Test public album sync and one-photo quality test.
9. Test portrait/landscape, Shuffle, controls, auto-start, Frameo/HOME behaviour, and a real cold boot.

### Existing app data is device-local

Installing FrameTest on another frame creates a new app-private data directory. The old frame's 38+ saved JPGs, preferences and album-folder name do not automatically move to the new frame. The new frame can fetch the public album again. If a manual migration is needed, design and test an explicit export/import feature rather than copying private app data blindly.

### Wireless debugging (when supported)

On Android versions/devices that support Wireless Debugging:

1. Put PC and frame on the same trusted Wi-Fi.
2. Open Developer Options → Wireless Debugging.
3. Choose Pair device with pairing code.
4. Run `.\adb pair IP:PAIRING_PORT` and enter the code.
5. Run `.\adb connect IP:CONNECTION_PORT` using the separate connection address/port shown by Android.
6. Verify with `.\adb devices`.

Wireless debugging support varies. USB is the preferred first setup route.

---

## 14. Troubleshooting notes

### ADB device is missing

- Use a USB data cable.
- Try another PC USB port.
- Accept the USB debugging authorization prompt.
- Check Windows driver support for the device.
- Run `.\adb kill-server` then `.\adb start-server`.
- In PowerShell use `.\adb`, not `adb`, when running from `C:\platform-tools`.

### ADB says `unauthorized`

Unlock the frame, accept the computer's RSA fingerprint prompt, then run `.\adb devices` again.

### `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

Most likely the APK signer differs from the installed app. Verify the APK signer and use the same keystore. Do not uninstall if preserving app-private data matters.

### `INSTALL_FAILED_VERSION_DOWNGRADE`

The APK version code is lower than the installed version. Increase the version code in `app/build.gradle`; do not reuse an older version code for an update.

### Google Photos chain validation failure

- Check the frame's date/time and time zone.
- Check the same album link from a PC on the same network.
- Capture the exact app error/logcat exception.
- Consider old Android firmware/root CA store or network HTTPS interception as possibilities, not assumptions.
- Do not disable TLS certificate validation.
- Do not install random root certificates.
- Do not replace the manufacturer WebView as a workaround for the native fetcher.

### Album parsing suddenly stops working

Google may have changed the undocumented public page or RPC protocol. Inspect the exact HTML/response format and parser assumptions. Keep the saved photo collection safe; do not add destructive cleanup or replace saved images until a complete parse/download succeeds.

### Existing photos do not change after selecting `=d`

This is expected: the downloader reuses an existing non-empty `{photoId}.jpg` and does not redownload it merely because quality changed. A deliberate upgrade-existing-photos feature would need a staged download, validation, atomic replace and rollback plan.

### App starts manually but not after reboot

Check the receiver/boot broadcast, manufacturer auto-start settings, background-launch restrictions and battery optimisation. Do not alter system apps without a specific reason.

---

## 15. Safe engineering rules for future changes

1. **Start from the latest working source ZIP**, currently v17, not the original WebView project.
2. Keep a separate copy for every version (`FrameTest-v17`, `FrameTest-v18`, etc.). Never overwrite the last known-good project.
3. Preserve `applicationId = com.codex.frametest`.
4. Increase `versionCode` for every update.
5. Preserve the original debug keystore and verify the signer before installation.
6. Never uninstall the working app or clear its app data just to test a new APK.
7. Do not alter `/system/app/webviewzh/webviewzh.apk`, disable system WebView, or bypass package signature checks.
8. Do not disable TLS certificate validation.
9. Protect existing album photos. New features that replace files must download to a temporary file, verify HTTP status and image decodability, then replace atomically; retain the old photo if anything fails.
10. Test one sample image before changing collection-wide quality behaviour.
11. Preserve the current public-album HTTPS host validation.
12. Treat Google's public shared-album HTML/RPC format as unstable and undocumented.
13. When possible, add diagnostics instead of silently swallowing exceptions.
14. Test a real cold boot and full sync on the actual frame after each release.
15. Distinguish static source inspection from a real Android Studio build and physical-device test. Do not claim a feature is device-verified until it has been tested on the frame.

---

## 16. Known gaps / future ideas

These are not claims that the feature already exists; they are possible future work.

- [ ] Upgrade existing saved photos to higher quality safely, one file at a time.
- [ ] Export/import photo collection and settings to move to a new frame.
- [ ] Optional setting to persist slideshow interval and photo order (currently default/session behaviour as documented above).
- [ ] Add a true low-storage warning threshold; current dashboard reports space but does not implement a low-space alarm.
- [ ] Improve structured TLS/network diagnostics without weakening validation.
- [ ] Evaluate a supported Google Photos API route if eligible (e.g. partner/ambient access); do not assume the current public-album scraper is a permanent API.
- [ ] Make startup delay configurable.
- [ ] Add a frame compatibility report screen for new hardware.

---

## 17. Original source recovery location

The original recovered source workspace from Codex was found at:

`C:\Users\chakr\Documents\Codex\2026-11-14\referenced-chatgpt-conversation-this-is-an\work\FrameTest`

The Codex session logs were under:

`%USERPROFILE%\.codex\sessions\`

The original project workspace is useful for historical comparison, but the v17 source ZIP is the current baseline. Preserve the Codex session `.jsonl` history if you want to reconstruct decisions or file paths later.

---

## 18. Bootstrap prompt for a future ChatGPT / Codex session

Copy this section and attach the latest FrameTest source ZIP (currently v17), and optionally the latest working APK. Do **not** attach `debug.keystore`.

> I have an Android digital photo frame project called **FrameTest**. The latest known-good baseline is **v17.0**, package `com.codex.frametest`, versionCode 17, minSdk 28 / Android 9, targetSdk 28. The source is a native Java Android app.
>
> Please inspect the attached source ZIP before proposing or making changes. Treat it as the source of truth. Preserve the current architecture and all working behaviours unless I specifically ask to change them.
>
> Architecture: `BootReceiver` → `BootChoiceActivity` (30-second auto-choice) → `MainActivity` (30-second saved-photo auto-start), native `GooglePhotosAlbumFetcher` for public Google Photos album retrieval, native `DownloadTask` using `HttpURLConnection`, app-private local JPEG storage, local `ImageTask` slideshow decoding, and `StorageQualityActivity` for storage reporting and one-photo download-quality testing.
>
> Current behaviours to preserve: no WebView for album retrieval; public Google Photos shared-album URL editor; manual and periodic 30-minute sync; saved-photo reuse; preserve old photos on failed/partial sync; download quality options Standard (`=w1920-h1080`), High (`=w2560-h1440`) and best-available request (`=d`); portrait default; 30-second startup and home-menu timers; no centered Loading overlay during normal photo transitions; 15-second default slide interval; Shuffle as the default order with Sequential still available; Previous/Pause/Next/Sync now/Done controls; and the Storage & Photo Quality screen.
>
> Important constraints: keep applicationId `com.codex.frametest`; increase versionCode for each release; use the existing Windows debug keystore (I will build locally, do not ask me to upload the keystore); never uninstall the existing app or clear its data; do not modify/disable the manufacturer's system WebView or Frameo; do not bypass HTTPS certificate validation; and never silently replace saved photos. For photo replacement, use temporary files, validate successful HTTP/image decoding, then atomic replacement with rollback.
>
> The existing photo frame is model `DPF1405iM`, Android 9 / API 28, ABI `armeabi-v7a`, security patch `2020-09-05`. Other frames must be inspected individually before assuming compatibility. The current public shared-album retrieval protocol is undocumented Google Photos webpage/RPC behaviour and can change.
>
> Before coding: inspect all Java files, manifest and Gradle files; explain which files need changes; preserve all unrelated behaviour. After coding: provide the complete updated source project, change log, build steps, APK verification commands, and device test checklist. Clearly distinguish source checks from an actual Android Studio build or physical-device test.

---

## 19. Quick handoff facts

| Question | Answer |
|---|---|
| What app is this? | Native Java Android photo slideshow named FrameTest. |
| Current working version? | v17.0, user-confirmed working. |
| Package ID? | `com.codex.frametest` |
| Minimum Android? | Android 9 / API 28. |
| Current frame? | `DPF1405iM`, 32-bit ARM (`armeabi-v7a`). |
| Album fetcher? | `GooglePhotosAlbumFetcher` (native HTTPS; undocumented Google public-page protocol). |
| Does it use WebView for album sync? | No, not in v14+ architecture. |
| Where are photos stored? | App-private `files/<active-album-folder>/`. |
| Default orientation? | Portrait. |
| Default order? | Shuffle. |
| Default slide interval? | 15 seconds. |
| Startup timeouts? | 30 seconds at each of two stages. |
| Automatic sync interval? | Every 30 minutes while slideshow is running. |
| How to update? | Same package + same signing key + higher versionCode + `adb install -r`. |
| Can the old WebView be removed? | No. Leave the manufacturer's system WebView untouched. |
| Best future starting point? | Latest working FrameTest source ZIP, currently v17. |

> [!success] End of handoff note
> Attach this note and the latest working FrameTest source ZIP to a future session. That should provide enough context to resume development without rediscovering the project history from scratch.
