[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · **Deutsch** · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt – ein Flip-Clock- und Fokus-Timer für Windows auf einem rein schwarzen OLED-Bildschirm">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Herunterladen für Windows"></a>

</div>

<br>

Sie möchten die Zeit groß sehen und konzentriert bleiben – aber die Systemuhr ist winzig und Uhren-Websites sind voller Werbung. **Flipt** ist eine große Flip-Clock auf einem rein schwarzen Bildschirm plus einem 25-Minuten-Fokus-Timer. Kein Installationsprogramm, kein Netzwerk, kein Durcheinander.

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Features: Flip-Clock, Fokus-Timer, OLED schwarz, Vollbild, minimal, winzig">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 Exe, 33 KB, 0 Abhängigkeiten, 25-Minuten-Timer">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Tasten: F11 Vollbild, M Uhr oder Timer, Leertaste Start und Pause, Pfeile ±5 Minuten, R Zurücksetzen, H 12/24 Stunden, T immer oben, Q Beenden">

## Installieren

1. Herunterladen [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) und legen Sie es in einem permanenten Ordner ab, z.B. `%LOCALAPPDATA%\Flipt`.
2. Führen Sie es aus. Wenn Sie möchten, können Sie es an den Startbildschirm oder die Taskleiste anheften.

Erfordert Windows 10 oder 11: . NET Framework 4.8 ist integriert.

> Windows SmartScreen warnt möglicherweise vor einem unbekannten Herausgeber, da die Datei nicht mit einem kostenpflichtigen Zertifikat signiert ist. Klicken Sie auf „Weitere Informationen → Trotzdem ausführen“ oder erstellen Sie es selbst.

<details>
<summary><b>So überprüfen Sie, ob die Exe-Datei aus diesem Code erstellt wurde</b></summary>

Jede Veröffentlichung wird von GitHub Actions aus dem Quellcode erstellt und GitHub signiert die Build-Herkunft:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

Die SHA-256-Prüfsumme wird in jeder Version neben der Exe-Datei ausgeliefert (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## Aus dem Quellcode erstellen

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

Der C#-Compiler wird mit Windows geliefert – es muss nichts installiert werden.

| Datei | Was ist drin? |
|---|---|
| `Flipt.cs` | Fenster, Flip-Kacheln, Timer, Schaltflächen |
| `flipt.ico` | Symbol: ein 3×3-Punktgitter, das ein F bildet |
| `app.manifest` | Läuft ohne Admin-Rechte |
| `tools/readme/` | README-Bildgenerator (`npm install && node build.mjs`) |

## Code-Signing-Richtlinie

Kostenlose Codesignierung bereitgestellt von [SignPath.io](https://signpath.io), Zertifikat von [SignPath Foundation](https://signpath.org).

- **Was ist unterschrieben?:** nur der Beamte `Flipt.exe` dass GitHub Actions aus diesem Repository erstellt, wenn a `v*` Tag wird gepusht (siehe `.github/workflows/release.yml`). Builds von Forks, Branches oder lokalen Maschinen werden niemals signiert.
- **Teamrollen:** Committer, Prüfer und Genehmiger jeder Signierungsanfrage — [@sailxx](https://github.com/sailxx). Für die Konten GitHub und SignPath ist eine Zwei-Faktor-Authentifizierung erforderlich.
- **Privatsphäre:** Dieses Programm überträgt keine Informationen an andere vernetzte Systeme, es sei denn, der Benutzer oder die Person, die es installiert oder bedient, fordert dies ausdrücklich an.
- **Überprüfung:** Neben der Signatur enthält jede Version eine SHA-256-Datei und eine GitHub-Build-Herkunftsbescheinigung (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## Lizenz

[MIT](LICENSE) © sailxx
