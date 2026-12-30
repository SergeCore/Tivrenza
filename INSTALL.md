# Install and configure on Android TV

[Русский](INSTALL.ru.md) · [Home](README.md)

## Which application does what?
- **TorrServe** is an Android client that can install and run TorrServer (MatriX) on a TV box. The engine retrieves authorized torrent content and streams it to a player over the network, using buffering rather than waiting for the entire download.
- **Tivrenza** is the phone-based graphical server manager and controller: settings, streams, cache, transfer statistics and media controls.
- **Tivrenza TV** is an optional remote playback module for compatible Android TV devices; it is bundled with Tivrenza's phone APK and does not replace TorrServer.

## 1. Install TorrServe
1. Download the Android APK from [official TorrServe releases](https://github.com/YouROK/TorrServe/releases). Avoid unofficial repackaged files.
2. Copy the APK to your box using USB or a trusted file transfer app. Open the APK and, if Android requests permission to install from that source, grant it only for installation.
3. Launch TorrServe. In its Updates menu, download the server from the network and start it. Alternatively, configure an existing remote server. See the [official TorrServe instructions](https://github.com/YouROK/TorrServe).
4. Check the server is running. On the box, the usual local address is `http://127.0.0.1:8090`. From your phone, use the box's actual LAN IP and configured port (normally 8090). Do not expose this port to the internet.

## 2. Connect Tivrenza on your phone
1. Install [Tivrenza](https://github.com/SergeCore/Tivrenza/releases). Connect your phone and TV box to the same trusted local network.
2. Tap refresh to discover available servers; if discovery fails, enter the actual address and port in a named server profile (you can save separate profiles for different rooms or devices; example: `192.168.1.50:8090`).
3. Check connectivity and client/server versions. If TorrServer requires authentication and denies access, check whether your chosen connection is supported; do not disable authentication or expose the server to the internet.
4. Configure cache, buffering and connection settings. Start with server defaults on devices with limited memory.
5. Tap the **+ / torrent / magnet** button, choose an authorized magnet or .torrent, and inspect the overall and individual streaming matrices.

## 3. Optional TV playback control
1. Enable developer options and wireless debugging on a compatible box. Menu names vary by manufacturer and Android version; open pairing by code where supported.
2. In Tivrenza choose TV connection and your discovered device. Confirm pairing on your own TV and provide its displayed pairing code/address if needed.
3. Confirm installation of the bundled TV module. Devices without wireless pairing may require manual APK installation; USB connection depends on hardware.
4. Test playback, pause and seeking with a compatible player. After successful pairing, existing authorization should be reused. Only authorize your own phone on a trusted network.

## App updates

> **Important for older versions:** If the in-app update download fails, [download Tivrenza 1.81 APK](https://github.com/SergeCore/Tivrenza/releases/download/phone-production-181/tivrenza-phone-production-181.apk) and install it over the existing app without uninstalling. The signing certificate is unchanged. Redirect handling and download recovery are improved. If TV 0.28 cannot download the update, install the bundled module from Tivrenza 1.81 or [install TV 0.30 APK](https://github.com/SergeCore/Tivrenza/releases/download/tv-production-30/tivrenza-tv-production-30.apk) over the existing TV app.

The home screen offers a new signed phone update when available. Tap the offer to download and install; Android asks you to confirm installation. The phone and bundled TV companion 0.30 each have a single automatic check-and-download toggle; installation requires confirmation.

## Troubleshooting
Confirm that TorrServer is running, both devices share a local network (guest Wi-Fi may isolate them), and the IP and port are correct. Verify the server address in your phone browser. Do not remove profiles or reinstall when a connection temporarily fails.

## Official links
- [TorrServe APK](https://github.com/YouROK/TorrServe/releases)
- [TorrServer engine and documentation](https://github.com/YouROK/TorrServer)
- [TorrServer releases for PC/NAS/other platforms](https://github.com/YouROK/TorrServer/releases)
- [Tivrenza releases](https://github.com/SergeCore/Tivrenza/releases) (current signed APKs for Android and TV).

Only use content you are authorized to obtain and distribute.
