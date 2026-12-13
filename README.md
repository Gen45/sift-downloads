# Sift downloads

[Create a Sift account or sign in](https://sift-seven-fawn.vercel.app/) to sync a private library across your devices.

[Download for Android](https://github.com/Gen45/sift-downloads/releases/latest/download/Sift-Android.apk) · [Download for Mac](https://github.com/Gen45/sift-downloads/releases/latest/download/Sift-Mac.zip) · [Release notes and checksums](https://github.com/Gen45/sift-downloads/releases/latest)

## Connect a device

1. In [Sift on the web](https://sift-seven-fawn.vercel.app/), open **Device keys** and choose **Create device key**. Keep the key private. It gives access to the whole library.
2. On Android, open **Settings → Private sync**, enter `https://sift-seven-fawn.vercel.app` and paste the key. Choose **Connect and sync**. Your existing local saves will join the library. One Android installation connects to one library.
3. On Mac, unzip Sift and move the app to Applications. Sign in with a new device key.

The signed APK is for Android 8 and newer on 64-bit ARM. The Mac build requires Apple silicon and macOS 14 or newer. It is ad-hoc signed and not notarized by Apple. macOS may block opening it. The [web app](https://sift-seven-fawn.vercel.app/) also works without an installation. Local Mac video transcription requires Homebrew Python 3, FFmpeg and whisper.cpp.
