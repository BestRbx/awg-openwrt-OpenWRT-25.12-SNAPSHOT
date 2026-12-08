![Release downloads](https://img.shields.io/endpoint?url=https%3A%2F%2Fslava-shchipunov.github.io%2Fawg-openwrt%2Fdownloads.json)

## Automatic configuration of AmneziaWG for OpenWRT version 23.05.0 and newer

1. If your router has enough available ROM, I recommend using the script described below only to install the necessary packages, and use podkop from user [@itdoginfo](https://github.com/itdoginfo) for selective traffic routing into the tunnel - the setup process is described in the [documentation](https://podkop.net/docs/tunnels/awg_settings/)

2. If you only need to install packages, I added the amneziawg-install script - it will automatically download packages from this repository for your device (only for the stable version of OpenWRT), and also offer to immediately configure the interface with the AmneziaWG protocol. If the user agrees, you will need to enter the config parameters that the script will request. The script will create an interface, configure firewall rules for it, and also **enable redirection of all traffic through the AmneziaWG tunnel** (check the Route Allowed IPs box in the Peer settings).
   To run the script, connect to the router via SSH, enter the command and follow the instructions on the screen:

```
sh <(wget -O - https://raw.githubusercontent.com/Slava-Shchipunov/awg-openwrt/refs/heads/master/amneziawg-install.sh)
```

3. There is also a non-interactive mode for simple package installation (without questions about configuring an interface with the AmneziaWG protocol and installing the `luci-i18n-amneziawg-ru` package):

```
sh <(wget -O - https://raw.githubusercontent.com/Slava-Shchipunov/awg-openwrt/refs/heads/master/amneziawg-install.sh) -en
```

4. In addition, for automatic configuration you can also use the [script](https://github.com/itdoginfo/domain-routing-openwrt) from user [@itdoginfo](https://github.com/itdoginfo). This script allows you to automatically download the necessary packages from those collected here and configure [point-by-point bypass of blocking by domains](https://habr.com/ru/articles/767464/) (instructions in Russian). Suitable if you have a weak router with insufficient ROM to install podkop and its dependencies

# Building packages for all devices that support OpenWRT

A script has been added to the repository that parses data on supported platforms from the OpenWRT page and automatically starts building AmneziaWG packages for all devices.
At the moment I have collected packages for all devices for OpenWRT versions:

1. [23.05.0](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v23.05.0)
2. [23.05.1](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v23.05.1)
3. [23.05.2](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v23.05.2)
4. [23.05.3](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v23.05.3)
5. [23.05.4](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v23.05.4)
6. [23.05.5](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v23.05.5)
7. AWG-2.0 [23.05.6](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v23.05.6)
8. [24.10.0](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v24.10.0) ([AWG-2.0 for 24.10.0](https://github.com/yanjore/awg-openwrt/releases/tag/v24.10.0) from fork)
9. [24.10.1](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v24.10.1) ([AWG-2.0 for 24.10.1](https://github.com/yanjore/awg-openwrt/releases/tag/v24.10.1) from fork)
10. [24.10.2](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v24.10.2) ([AWG-2.0 for 24.10.2](https://github.com/yanjore/awg-openwrt/releases/tag/v24.10.2) from fork)
11. AWG-2.0 [24.10.3](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v24.10.3)
12. AWG-2.0 [24.10.4](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v24.10.4)
13. AWG-2.0 [24.10.5](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v24.10.5)
14. AWG-2.0 [24.10.6](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v24.10.6)
14. AWG-2.0 [24.10.7](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v24.10.7)
14. AWG-3.1 [24.10.8](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v24.10.8)
15. AWG-2.0 [25.12.0](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v25.12.0)
16. AWG-2.0 [25.12.1](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v25.12.1)
17. AWG-2.0 [25.12.2](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v25.12.2)
18. AWG-2.0 [25.12.3](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v25.12.3)
20. AWG-2.0 [25.12.4](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v25.12.4)
21. AWG-3.1 [25.12.5](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v25.12.5)

I also ran the build for version [22.03.7](https://github.com/Slava-Shchipunov/awg-openwrt/releases/tag/v22.03.7), but the build ended with an error for two platforms. Since this is a fairly old version of OpenWRT, I did not bother to figure out what the problem was.

## Selecting packages for your device

In accordance with the paragraph [Specify variables for builds](https://github.com/itdoginfo/domain-routing-openwrt/wiki/Amnezia-WG-Build#%D1%83%D0%BA%D0%B0%D0%B7%D1%8B%D0%B2%D0%B0%D0%B5%D0%BC-%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B4%D0%BB%D1%8F-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8) (instructions in Russian) determine `target` and `subtarget` of your device. Then go to the release page corresponding to your OpenWRT version, then search the page (Ctrl+F) to find 3 packages whose names end in `target_subtarget.ipk` corresponding to your device. For AWG 2.0 version, Russian localization package luci-i18n-amneziawg-ru is also available

## How to run a build for all supported devices

1. Create a fork of this repository
2. Switch to the Actions tab and enable Github actions (they are disabled for forks by default)
3. Then go to the Code tab => Releases (on the right side of the screen) => Draft a new release
4. Click Choose a tag and create a new tag in the vX.X.X format, where you need to substitute the required OpenWRT version for X.X.X, for example, v23.05.4
5. Select the `master` branch as the target
6. Enter Release title
7. Click the green Publish release button at the bottom

For public repositories, Github provides unlimited use of runners, I had up to 20 parallel jobs running. Each job takes about 10-15 minutes, the total build time is about 60 minutes.

## Building packages for a specific platform

You can see how to start building AWG 1.0 packages for a specific platform in the [wiki instructions](https://github.com/itdoginfo/domain-routing-openwrt/wiki/Amnezia-WG-Build) (instructions in Russian). Building for one device will take about 2 hours.

AWG 2.0 can be built for a specific platform as follows:

1. Create a fork of this repository
2. Switch to the Actions tab and enable Github actions (they are disabled for forks by default)
3. On the left in the list of actions, select the Create Release on Tag action
4. On the right, click the Run workflow button
5. In the opened list, specify the OpenWRT version (for example, 24.10.3), a list of targets separated by commas (for example, stm32,ramips), a list of subtargets separated by commas (for example, stm32mp1,mt7621). The build will be performed only for existing target/subtarget pairs
6. Click the green Run workflow button
   Building for one device will take about 10-15 minutes. A release with the specified OpenWRT version should be created

## AWG 3.1

Packages are built from AmneziaWG 3.1: kernel module `v3.1.20260906`, tools `v3.1.20260812`.

In addition to the 2.0 parameters the following are available:

| Parameter                   | UCI option                        | Description                              |
| --------------------------- | --------------------------------- | ---------------------------------------- |
| `HeaderProtectionKey`       | `awg_header_protection_key`       | Key used to encrypt and obfuscate packet headers |
| `ContentPaddingAddition`    | `awg_content_padding_addition`    | Additional randomized padding for Transport packets |
| `RekeyAfterTime`            | `awg_rekey_after_time`            | Seconds before session renegotiation starts |
| `RekeyTimeout`              | `awg_rekey_timeout`               | Handshake timeout before another attempt is made |
| `RejectAfterTime`           | `awg_reject_after_time`           | Seconds before current-session data is rejected and a new handshake is started |
| `KeepaliveTimeout`          | `awg_keepalive_timeout`           | Delay before sending a keepalive after data is received if nothing was sent |
| `MaxHandshakeAttempts`      | `awg_max_handshake_attempts`      | Limit on handshake retries after timeouts |

`H1`—`H4`, `PersistentKeepalive`, `ContentPaddingAddition`, `RekeyAfterTime`,
`RekeyTimeout`, `RejectAfterTime`, `KeepaliveTimeout` and
`MaxHandshakeAttempts` accept either a single value or a range such as `10-20`,
in which case the effective value is picked randomly within those bounds.

`HeaderProtectionKey` is a shared 32-byte key represented as Base64 in the
configuration. It is not a range and must be identical on both ends. When
header protection is enabled, each of `S1`—`S4` must be at least 12. Using
non-default `H1`—`H4` values together with header protection is technically
allowed, but not recommended.

Two switches were added in 3.1:

| Parameter        | UCI option            | Description                                             |
| ---------------- | --------------------- | ------------------------------------------------------- |
| `RandomTrailers` | `awg_random_trailers` | Appends padding of a random length to messages          |
| `DisableCookies` | `awg_disable_cookies` | Disables sending `Handshake Cookie Reply` messages      |

`RandomTrailers` changes packet sizes, so it has to be enabled on both ends of
the tunnel: a peer with the option off drops handshakes carrying the extra
bytes. For Transport packets, `ContentPaddingAddition` takes precedence: when
it is set, `RandomTrailers` does not apply to them.

For handshake messages, `RandomTrailers` appends random bytes. For Transport
packets, it appends zero bytes before encryption.

`DisableCookies` only affects sending `Handshake Cookie Reply` messages;
received cookies are still processed. Enabling it disables the outgoing part
of WireGuard's built-in protection against handshake-flood DoS attacks.
