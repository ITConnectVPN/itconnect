<p align="center">
  <img src="assets/readme/hero.svg" width="100%" alt="IT Connect - VPN client for Windows, Mac, Android and TV">
</p>

<p align="center">
  <a href="https://github.com/ITConnectVPN/itconnect/releases/latest"><img src="https://img.shields.io/github/v/release/ITConnectVPN/itconnect?label=release&color=b8e04a&labelColor=0c1d18" alt="latest release"></a>
  <img src="https://img.shields.io/badge/Windows%20%C2%B7%20Mac%20%C2%B7%20Android%20%C2%B7%20TV-0c1d18" alt="Windows, Mac, Android, TV">
  <a href="#download"><img src="https://img.shields.io/badge/VirusTotal-every%20release-2ea043?labelColor=0c1d18" alt="every release is checked on VirusTotal"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-free-555?labelColor=0c1d18" alt="license: free, closed source"></a>
</p>

<p align="center"><a href="README.md">Русский</a> · <a href="https://itconnect.app/">Website</a></p>

**IT Connect** is a VPN client for Windows, macOS, Android phones and Android TV. Add a subscription from any VPN provider or a single key, pick a server and press one button. The interface is in Russian.

- **Any subscription.** VLESS, VMess, Trojan, Shadowsocks, Hysteria, TUIC, WireGuard and AmneziaWG links; Clash, sing-box and Xray JSON configs. Core: [Xray-core](https://github.com/XTLS/Xray-core), with [mihomo](https://github.com/MetaCubeX/mihomo) as a helper for protocols Xray does not support.
- **Service protection.** Pick services (Claude, ChatGPT, Cursor, Figma, exchanges, Telegram or your own apps) and IT Connect lets them out only through a server in a country where they work. Wrong country or VPN down - the service stays offline, everything else keeps working. On Android, protection works while the VPN is on.
- **Leak check.** IP address, country as seen by the services, IPv6, DNS and time zone.
- **Split tunneling without editing configs.** Ready modes: everything through the VPN, Russian sites direct, or only the sites that don't open directly go through the VPN. Your own rules for sites, IP addresses and subnets, ports, programs (Windows and Mac) and TCP/UDP: through the VPN, direct or blocked; your rules win over the mode. On Android, either only selected apps use the VPN or all except selected. A LAN switch keeps printers and shared folders off the VPN.
- **A separate server per program** (Windows and Mac): up to five servers at once, e.g. Claude Code through a personal server, Telegram through another one, a banking app bypassing the VPN.
- **Kill switch, fallback servers (also per protected service), TV pairing by QR code, portable Windows build.**

## Compared with other clients

|  | IT Connect | Hiddify | Happ, v2rayN, v2RayTun | App guards ¹ |
|---|---|---|---|---|
| Connects the VPN itself | ✅ | ✅ | ✅ | no |
| Subscriptions and keys from any provider | ✅ | ✅ | ✅ | no |
| Separate server per program, several at once | ✅ up to five | no | no | no |
| Service goes online only via a suitable country | ✅ | check only ² | no | ✅ freezes the app |
| Fallback server per service | ✅ | no | no | no |
| Kill switch | ✅ | ✅ ² | depends on the app | selected apps only |
| Leak check | ✅ | ✅ ² | not documented | partly |
| TV | ✅ pairing by QR | ✅ | Happ: yes | no |
| Platforms | Windows, Mac, Android, TV | Windows, Mac, Linux, Android, TV, iPhone | Happ: Windows, Mac, Linux, Android, TV, iPhone | Windows, Mac, Linux |
| Source code | closed, builds checked on VirusTotal | open | v2rayN open; Happ, v2RayTun closed | closed |
| Price | free | free | free, v2RayTun has paid features | paid |

<sub>¹ Apps that don't connect a VPN or change your IP themselves: they run next to your VPN, watch selected apps and stop them if the VPN drops or the country changes. ² Hiddify 6.0, a pre-release as of December 2026. Based on public descriptions and release notes, December 2026. Spotted a mistake? [Open an issue](https://github.com/ITConnectVPN/itconnect/issues/new/choose).</sub>

## Download

| Device | File | Requirements |
|---|---|---|
| Windows | [Installer](https://github.com/ITConnectVPN/itconnect/releases/latest/download/ITConnect-Setup-windows-x64.exe) · [portable](https://github.com/ITConnectVPN/itconnect/releases/latest/download/ITConnect-windows-x64-portable.zip) | Windows 10/11, 64-bit |
| Mac | [.pkg](https://github.com/ITConnectVPN/itconnect/releases/latest/download/ITConnect-macos.pkg) | macOS 13+, Apple silicon or Intel |
| Android | [APK](https://github.com/ITConnectVPN/itconnect/releases/latest/download/ITConnect-android-arm64.apk) | Android 8+ |
| TV | [Universal APK](https://github.com/ITConnectVPN/itconnect/releases/latest/download/ITConnect-android-universal.apk) | Android TV, Google TV |

Every release ships `SHA256SUMS.txt` and VirusTotal reports. The Android APK is signed with our key (certificate SHA-256 `7B:EC:C4:E4:D3:2A:94:42:56:52:B2:53:F3:E4:B9:EF:4F:ED:95:65:21:53:6D:92:31:90:97:2D:D6:35:71:16`); in-app updates are signature-checked.

See [PRIVACY.md](PRIVACY.md) for every request the app makes, [SECURITY.md](SECURITY.md) to report a vulnerability, and [LICENSE](LICENSE) / [NOTICE](NOTICE) for terms and open-source components.
