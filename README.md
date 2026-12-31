# DocumentsUI Launcher

Tiny Android shell app that opens Android's hidden DocumentsUI / system Files app from a normal home-screen icon.

It does not implement a file manager. It only launches DocumentsUI activities, with a document-picker fallback.

Package: `com.ryan.documentsui.launcher`

## Icon

The launcher icon resources were extracted from Google's DocumentsUI (`com.google.android.documentsui`) Files 17 APK so Android adaptive/themed icons match the system Files icon, including Google's monochrome layer.

## Install

Download `documentsui-launcher.apk` from this repository and install it, then add **Files** to your home screen.

## Root version

`documentsui-launcher-root.apk` is a separate version that tries to open DocumentsUI at internal storage root instead of Downloads. It installs alongside the normal version as **Files Root**.

## Versions

- `documentsui-launcher.apk` — **Files**: DocumentsUI default location, duplicate windows allowed.
- `documentsui-launcher-single.apk` — **Files Single**: DocumentsUI default location, duplicate windows prevented.
- `documentsui-launcher-root.apk` — **Files Root**: internal storage root, duplicate windows allowed.
- `documentsui-launcher-root-single.apk` — **Files Root Single**: internal storage root, duplicate windows prevented.
- `documentsui-launcher-config.apk` — **Files** (configurable): choose root/default location and duplicate/single window behavior. Tap Files once, then long-press icon and choose Settings. Long-press Open file can pick and open files/APKs through Android chooser/installer.

Vibecoded with AI assistance, directed and tested by Ryan10123.
