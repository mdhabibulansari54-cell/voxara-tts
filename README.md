# Voxara TTS

An Android text to speech app. It speaks with voices you download, and it can be the phone's speech engine so every app reads with the voice you chose. It works offline once a voice is downloaded, and it is built to be used with a screen reader: every control has a spoken label.

## Voices

The Voices tab holds one list: the voices for the language you have selected. Tap a voice to hear a sample before downloading, then download it and use it.

- **English**: 28 voices, British and American, in Compact and Pro quality. About 21 to 24 MB each.
- **Hindi**: 3 voices. About 21 MB each.
- **Built-in Eloquence**: nine voices that need no download and no data connection.
- **eSpeak NG**: built in, with English, Hindi and Bengali data.

The Bengali voices were removed from the list in 2.57. If Bengali was the chosen language, the app clears that choice and says so.

The voices you download come from the Piper and sherpa-onnx voice projects and run on the phone. If Voxara has no voice for a language, it uses the phone's own voice for that sentence rather than staying silent.

Speed and pitch are saved to the voice you are using, so each voice keeps its own settings.

## Settings

- **Languages**: tick the languages you want, with a search by name or code, and a row that ticks them all.
- **Reading**: how much punctuation is read aloud, or your own list of punctuation signs; words to replace before they are spoken; abbreviations such as Mr and Dr read as full words; units such as km, kg, cm, mm, ml and lbs read as words.
- **Codes**: read the codes that arrive in notifications.
- **Clipboard**: read out what is on the clipboard now.
- **Tap sounds**: short sounds for taps, selections, scrolling and the back key, in any app.
- **Engine**: make Voxara the phone's speech engine, and a battery page so Android does not stop it in the background.
- **Updates**: the app checks by itself when it opens, and Check for update does it on demand.
- **Log**: a diagnostics report you can share when something goes wrong.

## What changed in 2.98

- **The language you choose is the language it reads in**, for everything, until you change it.
- **A piece of a sentence is no longer made twice**, so speech starts sooner.
- **Nothing about how it sounds has changed.**

## Installing

Download the newest APK and open it on the phone:

https://github.com/mdhabibulansari54-cell/voxara-tts/releases/latest/download/Voxara-TTS.apk

Android asks once to allow installing apps from this source.

## How the app updates itself

On opening, the app reads

    https://github.com/mdhabibulansari54-cell/voxara-tts/releases/latest/download/update.json

If that file names a higher versionCode than the one installed, the app offers the update. Update now downloads

    https://github.com/mdhabibulansari54-cell/voxara-tts/releases/latest/download/Voxara-TTS.apk

Both addresses stay the same for every release, so the app never needs a new address.

## Publishing a new version

1. Create a release tagged `v<version>`, for example `v2.54`.
2. Attach the APK as `Voxara-TTS.apk`. Keep that exact name.
3. Attach `update.json` with the new APK's `versionCode`, its `versionName`, the `downloadUrl` above, `apkName` `Voxara-TTS.apk`, and a `changes` array of what changed.
4. Any release that is not a draft or a prerelease becomes the latest automatically.

Keep both asset names unchanged from release to release. The addresses above point at whatever the latest release holds.
