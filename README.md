# Tivrenza — Torrent Stream Manager

![Tivrenza — Torrent Stream Manager, by SergeCore](brand/readme-banner.png)

**Your streaming engine. Your control.** · [Русский](README.ru.md)

Tivrenza is a dedicated graphical management interface for configuring, controlling and monitoring torrent streaming engines.

The app is in development at SergeCore. **There is no public build to install yet.**

## What's implemented in engineering builds?
- Enter, verify and save a compatible local streaming engine address. The connection check distinguishes a compatible reply, authentication requirement and a failed connection.
- Passively refresh the engine's stream list; view available transfer speeds, peer counts and cache fill without silently activating saved streams.
- Read five supported settings through trusted HTTPS; unavailable measurements are shown as unavailable, not zero.
- Submit magnet links or .torrent media descriptors to a compatible engine and choose an external player.
- Use an owner-enabled TV companion as a secondary viewing feature: local authenticated pairing, basic selected-player state and play/pause commands.

These are implemented software paths, not a claim that every engine, TV or player is compatible. An accepted request is not proof of actual playback.

## What comes next?
The primary product is the streaming engine management interface. Engineering builds now include connection, stream listing, available metrics and read-only settings. Additional lifecycle actions will appear only where an engine provides a supported API and testing confirms their behavior. The TV companion and playback remote remain supporting features, not the main product.

Editing settings, broader monitoring and hardware interoperability remain in development. Local automated checks passed; the reference engine and real Android/TV hardware have not yet passed end-to-end acceptance.

## Upstream Project
Tivrenza targets the documented network API of **[TorrServer (YouROK/TorrServer)](https://github.com/YouROK/TorrServer)**, maintained under the GitHub account YouROK with project contributors. The official development branch is [master](https://github.com/YouROK/TorrServer/tree/master) and its engine release family is MatriX. The upstream [MatriX.153 release](https://github.com/YouROK/TorrServer/releases/tag/MatriX.153) is an engineering reference, not a confirmed compatibility statement. The upstream engine is licensed under the [GNU General Public License version 3](https://github.com/YouROK/TorrServer/blob/master/LICENSE).

The engineering app is an independent graphical client: it communicates with a separately installed engine via its API and does not include that engine's executable or source code. Tivrenza does not claim ownership of TorrServer, and the two projects are not associated or endorsed unless explicitly stated by their owners. Only versions listed by a tested Tivrenza release will be supported.

## Supported devices and system requirements
The intended setup is an Android phone and compatible local streaming engine. A TV or media box running the companion is optional for viewing controls. No hardware model is certified and no public Android requirement is promised yet. Requirements and supported engines will be listed with the first tested release.

## Screenshots
The banner above is original product artwork. No release screenshots are available yet; artwork is not a screenshot of a working feature.

## Download and updates
No official APK or store listing is available today. A verified release will distinguish the **management app** from the optional **TV companion** and publish the version, tested devices and engines, APK, SHA-256 checksum and signed update information. Until then, do not install files claiming to be an official Tivrenza release.

## Privacy and support
When you choose to send a link or media descriptor, the selected engine receives it. Read [Privacy](PRIVACY.md) for what stays on the device and what may leave it. [Support](SUPPORT.md) explains how to report a problem without sharing passwords, pairing codes or private links.

## FAQ
**Does Tivrenza include a streaming engine or content service?** No. It is designed to manage a compatible engine you configure. It does not provide a media catalogue or subscription to content.

**Can I launch or stop a streaming engine from Tivrenza?** The first engineering slice checks and communicates with an existing engine. Future process-control actions depend on supported, verified engine APIs.

**Is there a subscription?** Nothing is on sale. Free and Tivrenza Pro are planned editions; pricing, features and availability have not been announced.

**Do I need a TV?** A TV companion is a secondary viewing feature. Engineering work is focused on managing the engine from a phone.

## Developer
**SergeCore** develops Tivrenza. This repository is for user information and official distribution, not the application's source code. [Release notes](CHANGELOG.md) · [Distribution terms](LICENSE) · [Third-party notices](NOTICE.md)
