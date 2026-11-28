[![Русский](https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-181717?style=for-the-badge)](README.ru.md)

# Clean Your TV Launcher Builds

Archived Android TV builds of the Clean Your TV launcher with a Bluetooth remote battery indicator. The newer build pairs the launcher with the standalone Remote Battery app.

[Download APKs and checksums](https://github.com/vkupyansky/clean-your-tv-launcher/releases/tag/v3.1)

## Pick a build

| APK | What it does |
| --- | --- |
| `clean-your-tv-launcher-3.1.apk` | Shows the battery level from Remote Battery in the top bar when enabled in a theme. |
| `remote-battery-1.0.apk` | Reads the level from a paired Bluetooth LE remote and shows it in a standalone panel. |
| `clean-your-tv-launcher-3.0.apk` | Earlier single-APK build that reads the battery level directly. |

## Install

Use Android TV or Google TV with Android 8.0 or later, a paired Bluetooth LE remote and [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools). Connect ADB using the device's debugging settings and verify that it appears in `adb devices`.

Install the 3.1 launcher and the add-on from the folder with the downloaded files:

```sh
adb install -r remote-battery-1.0.apk
adb install -r clean-your-tv-launcher-3.1.apk
adb shell am start -n io.github.vkupyansky.remotebattery/.BatteryActivity
```

Open the panel and allow Nearby devices if Android asks. Choose **Read now** with the remote awake. In Clean Your TV, accept the Remote Battery module card if offered.

To add the battery indicator to the 3.1 top bar, add this key to the JSON object in your existing theme, preserving its other settings. Apply the theme using the [Clean Your TV theme instructions](https://github.com/Gathin23/cleanyourtv/tree/095b71ad93d99ea28d94d97b06385709d354b795/themes).

```json
{
  "remote_battery": "io.github.vkupyansky.remotebattery"
}
```

Preview the launcher with `adb shell am start -n com.gathin.tvhome/.MainActivity`. Turn off debugging in the TV settings when done.

## Compatibility and checks

- The remote must expose its level through the standard Bluetooth LE Battery Service. A sleeping or unsupported remote may return no level.
- These archived APKs are Android-debug-signed. An installed build with the same package name and a different signing certificate cannot be updated in place. The 3.0 launcher is an alternative to 3.1, and both share the same package name.
- The three APKs were checked for ZIP integrity, Android package metadata and APK signatures. Live installation and remote readings were not re-tested for this archive.
- To verify the downloads, run `shasum -a 256 -c SHA256SUMS` from the folder containing all three APKs and the checksum file.

## Credits

Launcher builds are derived from [Clean Your TV by Gathin](https://github.com/Gathin23/cleanyourtv), under the [MIT license](LICENSE). See the bundled notices for [Outfit](licenses/Outfit-OFL.txt) and [AndroidX](licenses/AndroidX-Apache-2.0.txt).
