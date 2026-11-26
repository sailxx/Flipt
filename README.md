**English** · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt — a flip clock and focus timer for Windows on a pure black OLED screen">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Download for Windows"></a>

</div>

<br>

You want to see the time big and stay focused — but the system clock is tiny and clock websites are full of ads. **Flipt** is a large flip clock on a pure black screen plus a 25-minute focus timer. No installer, no network, no clutter.

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Features: flip clock, focus timer, OLED black, full screen, minimal, tiny">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 exe, 33 KB, 0 dependencies, 25-minute timer">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Keys: F11 full screen, M clock or timer, Space start and pause, arrows ±5 minutes, R reset, H 12/24 hours, T always on top, Q quit">

## Install

1. Download [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) and put it in a permanent folder, e.g. `%LOCALAPPDATA%\Flipt`.
2. Run it. Pin it to Start or the taskbar if you like.

Requires Windows 10 or 11: .NET Framework 4.8 is built in.

> Windows SmartScreen may warn about an unknown publisher because the file is not signed with a paid certificate. Click "More info → Run anyway", or build it yourself.

<details>
<summary><b>How to verify the exe was built from this code</b></summary>

Every release is built by GitHub Actions from source, and GitHub signs the build provenance:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

The SHA-256 checksum ships next to the exe in every release (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## Build from source

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

The C# compiler ships with Windows — nothing to install.

| File | What's inside |
|---|---|
| `Flipt.cs` | Window, flip tiles, timer, buttons |
| `flipt.ico` | Icon: a 3×3 dot grid forming an F |
| `app.manifest` | Runs without admin rights |
| `tools/readme/` | README image generator (`npm install && node build.mjs`) |

## Code signing policy

Free code signing provided by [SignPath.io](https://signpath.io), certificate by [SignPath Foundation](https://signpath.org).

- **What is signed:** only the official `Flipt.exe` that GitHub Actions builds from this repository when a `v*` tag is pushed (see `.github/workflows/release.yml`). Builds from forks, branches or local machines are never signed.
- **Team roles:** committer, reviewer and approver of every signing request — [@sailxx](https://github.com/sailxx). Two-factor authentication is required for the GitHub and SignPath accounts.
- **Privacy:** this program will not transfer any information to other networked systems unless specifically requested by the user or the person installing or operating it.
- **Verification:** besides the signature, every release carries a SHA-256 file and a GitHub build provenance attestation (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## License

[MIT](LICENSE) © sailxx
