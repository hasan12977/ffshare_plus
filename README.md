# <img src="fastlane/metadata/android/en-US/images/icon.png" height="32"> FFShare Plus

**FFShare Plus is an independent fork of [FFShare by caydey](https://github.com/caydey/ffshare).** Both apps use FFmpeg to compress images, videos, and audio on Android.

The original FFShare opens Android’s share sheet as soon as compression finishes. This fork lets you choose what to do next.

- **Save locally** lets you pick a folder for one or more compressed files.
- **Share** opens Android’s share sheet.

[Download FFShare Plus from GitHub Releases](https://github.com/hasan12977/ffshare_plus/releases). You can install it alongside the original FFShare.

## Screenshots from the original FFShare

<p align="left">
      <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/1.png" width="270">
      <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/2.png" width="270">
      <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/3.png" width="270">
      <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/4.png" width="270">
</p>

## Building

FFShare Plus uses the application ID `com.caydey.ffshare.plus`.

Use JDK 17, Android SDK platform 34 and build tools 36.0.0. Set ANDROID_HOME to your SDK directory. From the project root run

```sh
python3 prepare_ffmpeg.py
./gradlew assembleDebug
```

On Windows use `py prepare_ffmpeg.py` and `gradlew.bat assembleDebug`. The universal ARM APK is in `app/build/outputs/apk/debug/app-universal-debug.apk`.

The preparation script needs Git and Python 3. It pairs the [FFmpegKitNext v8.1.1 source](https://github.com/arthenica/ffmpeg-kit-next/tree/v8.1.1) with the ARM native libraries from the [official FFShare 2.0.0 release](https://github.com/caydey/ffshare/releases/tag/u2.0.0). It verifies the commit and APK checksum. Generated dependencies stay in the ignored app/libs directory. Skip preparation when using the bundled project ZIP with these files already present.

Alternatively, build the original AAR with `mkdir -p app/libs && ./build_ffmpegkit.sh` in the upstream Nix environment. Gradle prefers the AAR when present. Release signing uses the existing FFSHARE_RELEASE_* Gradle properties. Debug signing uses your local key. Android requires the same signing key for in-place updates.

## Used Libraries

- [FFmpegKitNext](https://github.com/arthenica/ffmpeg-kit-next)
- [Timber](https://github.com/JakeWharton/timber)
