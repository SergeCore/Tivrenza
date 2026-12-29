# Tivrenza — Torrent Stream Manager

![Tivrenza — Torrent Stream Manager, by SergeCore](brand/readme-banner.png)

**TV & Media Remote · A complete graphical control panel for TorrServer on Android.** · [Русский](README.ru.md)

Tivrenza connects your Android phone to a TorrServer instance and, optionally, an Android TV or media box. It puts everyday server administration, stream monitoring and playback controls in one place. You can manage the streaming engine without repeatedly opening its web interface or switching between separate utility apps.

It is useful when TorrServer runs on a TV box, a PC, a NAS or another device on your network and you want to monitor or control it from your phone.

## What you can do

- **Connect and manage servers:** discover a server on your local network, enter its IP and port manually if necessary, save multiple profiles, switch between them and check the connection and engine versions.
- **Configure the engine:** manage cache allocation, preload and read-ahead, transfer limits, network and tracker settings, and other supported server options. Save, restore or apply suggested settings for the available hardware.
- **Add and manage torrents:** send a .torrent file or magnet link, view the list of streams and their files, select what to watch, stop transfers or remove completed entries.
- **Monitor in real time:** the overall TorrServer cache matrix shows available buffered data and aggregate traffic. The per-torrent matrix shows cached blocks, reading window, current playback position and individual seed/peer and transfer statistics.
- **Control playback:** launch a compatible player on your connected television, pause, resume, stop, seek and adjust tracks or subtitles where the connected player supports them. See playback progress and remaining time.
- **Manage your TV setup:** connect to Android TV or a compatible box, install/manage the appropriate TV companion module and TorrServe client, and check their versions.
- **Diagnostics and updates:** optional diagnostics are separate from everyday warnings and the two matrices. Phone and TV updates are independently signed.

## Screenshots

Actual Tivrenza screens: server connection and playback, both independent cache matrices, server settings and the TV connection. Select any screenshot to view at full size.

<p align="center">
  <a href="screenshots/01-home-playback.jpg"><img src="screenshots/01-home-playback.jpg" width="220" alt="Playback controls" title="Playback controls"></a>
  <a href="screenshots/02-server-cache.jpg"><img src="screenshots/02-server-cache.jpg" width="220" alt="Overall cache" title="Overall cache"></a>
  <a href="screenshots/03-torrent-matrix.jpg"><img src="screenshots/03-torrent-matrix.jpg" width="220" alt="Torrent matrix" title="Torrent matrix"></a>
</p>
<p align="center"><b>Playback controls · Overall cache · Torrent matrix</b></p>
<p align="center">
  <a href="screenshots/04-server-settings.jpg"><img src="screenshots/04-server-settings.jpg" width="220" alt="Server settings" title="Server settings"></a>
  <a href="screenshots/05-tv-connection.jpg"><img src="screenshots/05-tv-connection.jpg" width="220" alt="TV connection" title="TV connection"></a>
</p>
<p align="center"><b>Server settings · TV connection</b></p>

The demonstration uses the open movie [Sintel](https://durian.blender.org/about/) — Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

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

Use **.torrent** or **Magnet** on the home screen and send the selected, authorized content to the server. Open the list of torrents to view files, speeds and buffer state. Select the stream and **Watch on TV** if you have a compatible TV connection. The overall cache matrix and torrent matrix help you see how the stream is loading.

### 4. Set up TV control if needed

Open **Connect to TV** and use **Refresh / find TV**. On a compatible box, enable the developer options and wireless debugging temporarily as required, use the device's pairing screen, and confirm the pairing on your own TV. Install the included Tivrenza TV module when prompted; the phone can also manage the TorrServe client on compatible devices. Once authorization is saved, it should be reused instead of asking again unnecessarily. Only authorize your own phone on a trusted network.

Detailed instructions, troubleshooting and official download links: [Full setup guide](INSTALL.md). Test with content you are authorized to obtain and distribute.

## Download and updates

| Component | Latest signed build |
| --- | --- |
| Tivrenza for Android phones | 1.63 |
| Tivrenza TV module | 0.28 (included in the phone APK) |

[Releases](https://github.com/SergeCore/Tivrenza/releases) · [Release notes](CHANGELOG.md) · [Full setup guide](INSTALL.md)

Public downloads are not available yet. Tivrenza supports signed update checks, downloading and installation prompts; the live update channel will become available when distribution starts. Use the same signed package to update without removing existing settings. Availability of features depends on the engine, device, and media player.

## Developer

**SergeCore** · [Privacy](PRIVACY.md) · [Support](SUPPORT.md) · [Release notes](CHANGELOG.md) · [Distribution terms](LICENSE) · [Third-party notices](NOTICE.md)
