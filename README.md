<div align="center">

# WoL Mobile

**Wake your machines from anywhere, with a single tap.**

Wake-on-LAN and SSH actions for Android, from home-screen widgets, Quick Settings tiles and app shortcuts. At home it sends the magic packet itself. When you're away, it asks a relay on your LAN to send it over SSH.

[![Latest release](https://img.shields.io/github/v/release/da-wilky/wol-mobile?style=flat-square&color=3ddc84)](https://github.com/da-wilky/wol-mobile/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/da-wilky/wol-mobile/total?style=flat-square)](https://github.com/da-wilky/wol-mobile/releases)
![Android 12+](https://img.shields.io/badge/Android-12%2B-3ddc84?style=flat-square&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Compose-7f52ff?style=flat-square&logo=kotlin&logoColor=white)
![Built with Nix](https://img.shields.io/badge/built%20with-Nix-5277c3?style=flat-square&logo=nixos&logoColor=white)
[![License: GPL-3.0](https://img.shields.io/github/license/da-wilky/wol-mobile?style=flat-square)](LICENSE)

[**Download the APK**](https://github.com/da-wilky/wol-mobile/releases/latest)

<br/>

<img src="docs/screenshots/actions.png" width="19%" alt="Actions"/>
<img src="docs/screenshots/actions-dark.png" width="19%" alt="Actions in dark mode"/>
<img src="docs/screenshots/hosts.png" width="19%" alt="Hosts and networks"/>
<img src="docs/screenshots/editor.png" width="19%" alt="Action editor"/>
<img src="docs/screenshots/log.png" width="19%" alt="Run log"/>

</div>

## Features

- **Wake from anywhere.** Each network has a presence check. On your home Wi-Fi the packet is broadcast directly and hosts are reached at their local addresses; elsewhere at their VPN addresses. Elsewhere it goes through the first reachable relay in an ordered list, for example a Raspberry Pi reached over a VPN such as NetBird, Tailscale or WireGuard.
- **SSH actions.** Run any command on a host (shutdown, reboot, a script) with an Ed25519 key generated on the device.
- **Live status.** Each host shows up or down, from a TCP probe or ping. After a wake or a shutdown, the app keeps checking until the host answers or goes quiet.
- **Trigger it from anywhere:**
  - 1×1 and resizable grid widgets, with optional status;
  - three Quick Settings tiles;
  - app shortcuts;
  - pinned home-screen icons that you can drop into folders.
- **Guarded.** Per action, you can require a confirmation, a fingerprint or the screen lock, from every trigger.
- **Feedback.** Running, success and failure states on widgets. A notification when something fails, and a log of recent runs with their output.
- **Private by design.** No accounts, no cloud and no backups. Private keys are encrypted with an Android Keystore key, and SSH host keys are pinned per host when you tap *Pin host key*, never silently in the background.
- **Edit mode.** The home screen only shows and runs your actions; tap the pencil to add, edit or reorder them and to manage hosts, networks and keys.

## How waking works

```mermaid
flowchart TD
    T(["Widget, tile or shortcut"]) --> P{"Home network<br/>reachable?"}
    P -->|"yes, at home"| B["Broadcast the magic packet<br/>over Wi-Fi"]
    P -->|"no, away"| S["SSH to the first<br/>reachable relay"]
    S --> R["Relay runs wakeonlan"]
    B --> H(["Host wakes"])
    R --> H
```

## Install

1. Download `wolmobile-<version>.apk` from [Releases](https://github.com/da-wilky/wol-mobile/releases/latest) and allow installs from your browser.
2. Optional: add the repository URL to [Obtainium](https://github.com/ImranR98/Obtainium) to get updates automatically.

Requires Android 12 or later.

## Setup

Tap the pencil on the home screen to get to the *Actions*, *Hosts* and *Keys* tabs.

1. **Keys:** generate a key and add its public key to `~/.ssh/authorized_keys` on the relay and on any host you want to control over SSH.
2. **Hosts:** add each machine:
   - its network, *local address* (used over Wi-Fi on its network), *VPN address* (used elsewhere) and the MAC address to wake it;
   - a status check: ping, plus an optional TCP port such as 22; up if either answers. After a wake, a host that doesn't answer within 2 minutes is reported as failed;
   - *Pin host key*: logins to an unpinned host refuse to run;
   - *logins* (name, user, key) if you SSH into it, e.g. `wol` on the Pi for the relay and `poweroff` on the desktop.
3. **Networks:** in the *Hosts* tab, tap the network header (a fresh install has "Home"):
   - *Presence host*: a host whose local address only answers on that LAN, e.g. the Pi, probed on its SSH port over Wi-Fi (bypassing the VPN). If its host key is pinned it must match, so another Wi-Fi where the same address answers doesn't count as home. Without a presence host, you're home when the Wi-Fi's subnet contains one of the network's local addresses (no verification).
   - *Wake*: the broadcast address and the relay command. It can use the placeholders `{mac}`, `{broadcast}` and `{port}`; the default is `wakeonlan {mac}` (install `wakeonlan` on the relays).
   - *Relays*: logins on hosts in that LAN, tried in order until one runs the command successfully.
4. **Actions:** wake a host, or run a command with a login. Turn on *Follow host status* for commands like poweroff. Optionally require unlock or confirmation, add the action to the app shortcuts (long-press the app icon) or pin it to the home screen.
5. **Quick Settings tiles:** assign actions to the three slots in *Settings* → *Quick Settings tiles*, then add the tiles from the Quick Settings edit panel.
6. **Widgets:** long-press the home screen → Widgets → *WoL action* (1×1) or *WoL actions* (resizable grid). Change a placed widget's actions and their order in *Settings* → *Home screen widgets*.

### Locking down the keys

The relay key only ever needs to wake hosts, so pin it to a forced command in the relay's `~/.ssh/authorized_keys`:

```
from="192.168.1.0/24,100.64.0.0/10",restrict,command="/usr/local/bin/wol-wake-gate" ssh-ed25519 AAAA... wolmobile
```

A forced command replaces the one the app requests, so the gate script has to read `$SSH_ORIGINAL_COMMAND` and run only `wakeonlan` with a valid MAC address.

Use a separate key for each SSH action such as poweroff, forced the same way:

```
restrict,command="sudo /usr/sbin/poweroff" ssh-ed25519 AAAA... wolmobile-poweroff
```

with a matching sudoers rule, e.g. `user ALL=(root) NOPASSWD: /usr/sbin/poweroff`.

Don't tap *Test login* on such a login: the forced command runs instead of the harmless test, so the host powers off.

## Development

### Build

```sh
nix develop -c ./gradlew testDebugUnitTest assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```

Headless emulator (Android 17), e.g. over SSH:

```sh
nix run .#emulator           # creates the AVD on first run, returns once booted, prints how to connect
nix develop -c ./gradlew installDebug
nix run .#emulator -- stop
```

Install, launch and stream the app's log on one device (serial from `adb devices`; omit it with a single device):

```sh
nix run .#debug -- pixel9.netbird.selfhosted:41111
```

To keep adb working after the phone leaves Wi-Fi (e.g. NetBird over mobile data), pair and connect once over Wireless debugging, then pin adbd to a port until the next reboot:

```sh
nix run .#adb-listen -- pixel9.netbird.selfhosted:41111 <port>
```

### Release

The keystore lives in Infisical (project `037393a2-6c04-42e4-b0d6-a16985200880`, folder `/wolmobile`) as `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS=wolmobile` and `KEY_PASSWORD` (same as `KEYSTORE_PASSWORD`; PKCS12 has no separate key password). Updates must be signed with the same key, so create it once:

```sh
cd "$(mktemp -d)"
nix develop ~/workspace/mine/wol-mobile -c keytool -genkeypair -v -keystore wolmobile.p12 -storetype PKCS12 \
  -alias wolmobile -keyalg RSA -keysize 4096 -validity 10000
base64 -w0 wolmobile.p12
shred -u wolmobile.p12
```

Infisical is only reachable over NetBird, so the release workflow uses copies in the repository secrets. Copy them after creating or changing the key (needs a one-time `nix run nixpkgs#gh -- auth login`):

```sh
nix run .#sync-secrets
```

Pushing a tag like `v1.0.0` builds the signed APK and attaches it to a GitHub release. [Obtainium](https://github.com/ImranR98/Obtainium) can track the releases for updates.

Local signed build: export `WOL_KEYSTORE` (path), `WOL_KEYSTORE_PASSWORD`, `WOL_KEY_ALIAS`, `WOL_KEY_PASSWORD`, then `./gradlew assembleRelease -PappVersion=1.0.0`.

## Notes

- If the VPN app forbids bypassing it, home detection fails and wakes always go through the relay.
- Status checks use the same address choice as SSH. They ping, resolving the name in the app first since the system ping can't resolve VPN names such as NetBird's, and with a TCP port set also connect to it; either answering counts as up, including a refused connection. With a widget's status enabled, checks run every ~15 minutes.
- SSH commands time out after 60 s. A dropped connection without exit status (e.g. `poweroff`) counts as success.
- *Settings* → *Transfer setup* exports hosts, networks, keys, logins, actions and tiles to a file and imports it into another install (e.g. debug → release, or a new phone), replacing what's there. Private keys in the file are encrypted with a passphrase (PBKDF2-SHA256, AES-GCM). Widgets need setting up again.

Built with Kotlin, Jetpack Compose, Glance, Room, WorkManager and [sshj](https://github.com/hierynomus/sshj).

## License

[GPL-3.0](LICENSE) © Samuel Wilk
