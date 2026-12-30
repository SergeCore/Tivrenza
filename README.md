# Tivrenza — Torrent Stream Manager

![Tivrenza — Torrent Stream Manager, by SergeCore](brand/readme-banner.png)

**A complete graphical control panel for TorrServer on Android.** · [Русский](README.ru.md)

Tivrenza connects your Android phone to a TorrServer instance and, optionally, an Android TV or media box. It puts everyday server administration, stream monitoring and playback controls in one place. You can manage the streaming engine without repeatedly opening its web interface or switching between separate utility apps.

It is useful when TorrServer runs on a TV box, a PC, a NAS or another device on your network and you want to monitor or control it from your phone.

**Current public beta: [Tivrenza 1.80](https://github.com/SergeCore/Tivrenza/releases/tag/phone-production-180) · TV companion 0.30 · Android 8.0+.**

> **Important for older versions:** If the in-app update download fails, [download Tivrenza 1.80 APK](https://github.com/SergeCore/Tivrenza/releases/download/phone-production-180/tivrenza-phone-production-180.apk) and install it over the existing app without uninstalling. The signing certificate is unchanged. Redirect handling and download recovery are improved. If TV 0.28 cannot download the update, install the bundled module from Tivrenza 1.80 or [install TV 0.30 APK](https://github.com/SergeCore/Tivrenza/releases/download/tv-production-30/tivrenza-tv-production-30.apk) over the existing TV app.

## What you can do

- **Connect and manage servers:** discover a server on your local network, enter its IP and port manually if necessary, save multiple profiles, switch between them and check the connection and engine versions.
- **Configure the engine:** manage cache allocation, preload and read-ahead, transfer limits, network and tracker settings, and other supported server options. Save, restore or apply suggested settings for the available hardware.
- **Add and manage torrents:** send a .torrent file or magnet link, view the list of streams and their files, select what to watch, stop transfers or remove completed entries.
- **Monitor in real time:** the overall TorrServer cache matrix shows available buffered data and aggregate traffic. The per-torrent matrix shows cached blocks, reading window, current playback position and individual seed/peer and transfer statistics.
- **Control playback:** launch a compatible player on your connected television, pause, resume, stop, seek and adjust tracks or subtitles where the connected player supports them. See playback progress and remaining time.
- **Playback information:** display the current torrent poster when available, explicit resolution and video format badges, seeders/peers and cache occupancy. Tap ⓘ for details and, on supported servers, one on-demand file analysis. Badges describe available metadata, not necessarily the active TV output.
- **Manage your TV setup:** connect to Android TV or a compatible box, install/manage the appropriate TV companion module and TorrServe client, and check their versions.
- **Diagnostics and updates:** optional diagnostics are separate from everyday warnings and the two matrices. Phone and TV updates are independently signed.

## Screenshots

Actual Tivrenza screens from the previous release; the playback card and add menu have been updated in 1.77: server connection and playback, both independent cache matrices, server settings and the TV connection. Select any screenshot to view at full size.

<p align="center">
  <a href="screenshots/01-home-playback.jpg"><img src="screenshots/01-home-playback.jpg" width="220" alt="Playback controls" title="Playback controls"></a>
  <a href="screenshots/06-home-connected.jpg"><img src="screenshots/06-home-connected.jpg" width="220" alt="Connected server (no active playback)" title="Connected server (no active playback)"></a>
  <a href="screenshots/02-server-cache.jpg"><img src="screenshots/02-server-cache.jpg" width="220" alt="Overall cache" title="Overall cache"></a>
</p>
<p align="center"><b>Playback controls · Connected server (no active playback) · Overall cache</b></p>
<p align="center">
  <a href="screenshots/03-torrent-matrix.jpg"><img src="screenshots/03-torrent-matrix.jpg" width="220" alt="Torrent matrix" title="Torrent matrix"></a>
  <a href="screenshots/04-server-settings.jpg"><img src="screenshots/04-server-settings.jpg" width="220" alt="Server settings" title="Server settings"></a>
  <a href="screenshots/05-tv-connection.jpg"><img src="screenshots/05-tv-connection.jpg" width="220" alt="TV connection" title="TV connection"></a>
</p>
<p align="center"><b>Torrent matrix · Server settings · TV connection</b></p>

The demonstration uses the open movie [Sintel](https://durian.blender.org/about/) — Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

## Manage several rooms and devices

Create named TorrServer profiles for each location, for example **Living room**, **Bedroom** or **PC / NAS**. Tivrenza stores up to 32 server profiles, including the address and port. Select a profile from the switcher to change the server you are viewing, without having to type its address again. Add, rename or edit profiles in the profile manager. For a single server, the switcher can be hidden.

TV connections and playback history are associated with the selected server profile, so you can set up the TV box corresponding to each room and switch to it. Each server retains its own stream list and settings. Switching the profile changes which server Tivrenza controls; it does not automatically move streams between servers.

**Example:** start a film on the living-room box, switch to the bedroom profile to inspect its cache and transfer rates, or manage the server running on a separate PC without disturbing the other server's configuration.

## Detailed server and playback tools

| Area | Available controls |
| --- | --- |
| Buffer and storage | RAM cache size, preload percentage, read-ahead, responsive reading, disk cache, server-side cache directory and clearing disk cache on stop when supported. |
| Network and bandwidth | Download/upload limits, disabling upload, per-torrent connection limits, peer port, idle torrent disconnect timeout, IPv6, TCP/uTP, UPnP, DHT, PEX and local peer discovery. |
| Trackers and engine | Tracker-list URL, trackers and retracker policy, peer encryption, local network advertisement and server name. Options depend on the engine version. |
| Media and history | .torrent and magnet import, file selection, preloading, rename/stop/remove entries, playback controls, remember viewing position, viewing history, supported audio and subtitle tracks. |
| Advanced engine features | DLNA, M3U playlists, display of active torrents in the file browser, JSON storage of engine settings/viewing history and supported debug logging. |
| Safe configuration | Read current settings before editing, show human-readable values, suggested cache settings, backup/restore previous settings and separate measurement/diagnostic tools. |
| TV and interface | Phone-based TV discovery and pairing, TV-module and TorrServe client management, Russian/English interface, appearance settings, signed phone/TV updates. |

The controls displayed depend on what the connected engine actually reports. Not every TorrServer build exposes every parameter; Tivrenza does not invent a value for an unavailable setting. The two cache matrices are live monitoring tools, not decorative charts. The diagnostics switch controls additional troubleshooting rather than ordinary status information.

## How TorrServe, TorrServer and Tivrenza work together

| Component | Purpose |
| --- | --- |
| [TorrServer (MatriX)](https://github.com/YouROK/TorrServer) | The engine. It retrieves authorized torrent data, buffers it in memory and makes it available to a compatible media player over the network. |
| [TorrServe](https://github.com/YouROK/TorrServe) | The Android client used on a TV box or Android device to install, run and configure the TorrServer engine, or connect to a remote engine. |
| Tivrenza | The graphical phone app for managing the engine, viewing cache statistics and controlling playback. |
| Tivrenza TV | The optional companion that connects Tivrenza's remote controls to a compatible Android TV or media box. It is included in the phone APK. |

Tivrenza is an independent client, not a replacement for the streaming engine, a media catalogue or a subscription service. TorrServe and TorrServer are third-party projects by YouROK and contributors; see their [engine documentation](https://github.com/YouROK/TorrServer) and [GPLv3 license](https://github.com/YouROK/TorrServer/blob/master/LICENSE).

## Getting started

### 1. Install and start TorrServer

**On Android TV or an Android media box:**
1. Download the Android APK from [official TorrServe releases](https://github.com/YouROK/TorrServe/releases). Transfer it to the box via a trusted file transfer app or USB and install it. If Android asks for permission to install from that source, grant it only as needed.
2. Open TorrServe, go to Updates and download the server from the network. Start the server. If TorrServer already runs on another device, select the existing remote server instead.
3. On the box, check that the server is running. The usual local web address is `http://127.0.0.1:8090`. From your phone, use the box's actual LAN IP address and configured port (normally 8090).

**On a PC or NAS:** download the appropriate platform build from [TorrServer releases](https://github.com/YouROK/TorrServer/releases), follow the [upstream installation instructions](https://github.com/YouROK/TorrServer#installation), and start it. The engine is managed the same way from Tivrenza. Keep the server on a trusted local network; don't expose its port to the internet.

### 2. Connect your phone

Install Tivrenza and connect the phone to the same network as the server. Tap refresh/discovery to find an available server. If discovery fails, enter the actual IP and port in a server profile (example: `192.168.1.50:8090`). The home screen shows whether the server is online, plus client and server versions when available. Start with default cache values; adjust them according to the device's memory and your streaming requirements.

### 3. Add a stream and watch

Tap the **+ / torrent / magnet** button on the home screen, choose **.torrent** or **Magnet** and send the selected, authorized content to the server. Open the list of torrents to view files, speeds and buffer state. Select the stream and **Watch on TV** if you have a compatible TV connection. The overall cache matrix and torrent matrix help you see how the stream is loading.

### 4. Set up TV control if needed

Open **Connect to TV** and use **Refresh / find TV**. On a compatible box, enable the developer options and wireless debugging temporarily as required, use the device's pairing screen, and confirm the pairing on your own TV. Install the included Tivrenza TV module when prompted; the phone can also manage the TorrServe client on compatible devices. Once authorization is saved, it should be reused instead of asking again unnecessarily. Only authorize your own phone on a trusted network.

Detailed instructions, troubleshooting and official download links: [Full setup guide](INSTALL.md). Test with content you are authorized to obtain and distribute.

## Download and updates

| Component | Latest signed build |
| --- | --- |
| [Tivrenza for Android phones — APK](https://github.com/SergeCore/Tivrenza/releases/download/phone-production-180/tivrenza-phone-production-180.apk) | 1.80 |
| [Tivrenza TV module — APK](https://github.com/SergeCore/Tivrenza/releases/download/tv-production-30/tivrenza-tv-production-30.apk) | 0.30 (included in the phone APK) |

[Releases](https://github.com/SergeCore/Tivrenza/releases) · [Release notes](CHANGELOG.md) · [Full setup guide](INSTALL.md)

The current APKs are available to download free of charge without a GitHub account. Tivrenza supports automatic signed update checks and APK downloads; the home screen offers the new version once it is detected, and the user confirms installation on the device. Application source code is not published: this repository is the official distribution page. Use the same signed package to update without removing existing settings. Availability of features depends on the engine, device, and media player.

## Developer

**SergeCore** · [Privacy](PRIVACY.md) · [Support](SUPPORT.md) · [Release notes](CHANGELOG.md) · [Distribution terms](LICENSE) · [Third-party notices](NOTICE.md)
