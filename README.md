# Voxara TTS

The Android text to speech app, built for Md Habibul Ansari.

## Installing

Download the newest APK and open it on the phone:

https://github.com/mdhabibulansari54-cell/voxara-tts/releases/latest/download/Voxara-TTS.apk

Android will ask once to allow installing apps from this source.

## How the app updates itself

When it opens, the app reads

    https://github.com/mdhabibulansari54-cell/voxara-tts/releases/latest/download/update.json

If that file names a higher versionCode than the one installed, the app offers the update. Update now downloads

    https://github.com/mdhabibulansari54-cell/voxara-tts/releases/latest/download/Voxara-TTS.apk

Both addresses stay the same for every release, so the app never needs a new address.

## Publishing a new version

1. Create a release tagged `v<version>`, for example `v2.52`.
2. Attach the APK as `Voxara-TTS.apk` (keep that exact name).
3. Attach `update.json`, with `versionCode` of the new APK, `versionName`, the `downloadUrl` above, `apkName` `Voxara-TTS.apk`, and a `changes` array of what changed.
4. Mark the release as the latest (any release that is not a draft or prerelease becomes latest automatically).

Keep both asset names unchanged from release to release. The addresses above point at whatever the latest release holds.
