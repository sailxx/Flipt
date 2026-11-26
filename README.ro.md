[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · **Română** · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt — un ceas cu flip și un temporizator de focalizare pentru Windows pe un ecran negru pur OLED">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Descărcați pentru Windows"></a>

</div>

<br>

Vrei să vezi timpul mare și să rămâi concentrat - dar ceasul sistemului este mic, iar site-urile web cu ceas sunt pline de reclame. **Flipt** este un ceas mare flip pe un ecran negru pur plus un temporizator de focalizare de 25 de minute. Fără instalator, fără rețea, fără dezordine.

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Caracteristici: ceas flip, cronometru de focalizare, OLED negru, ecran complet, minim, minuscul">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 exe, 33 KB , 0 dependențe, cronometru de 25 de minute">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Taste: F11 pe ecran complet, M ceas sau cronometru, Spațiu pornire și pauză, săgeți ±5 minute, R resetare, H 12/24 ore, T întotdeauna în partea de sus, Q ieșire">

## Instala

1. Descărcați [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) și puneți-l într-un folder permanent, de ex. `%LOCALAPPDATA%\Flipt`.
2. Rulați-l. Fixați-l în Start sau în bara de activități, dacă doriți.

Necesită Windows 10 sau 11: . Cadrul NET 4.8 este încorporat.

> Windows SmartScreen poate avertiza despre un editor necunoscut deoarece fișierul nu este semnat cu un certificat plătit. Faceți clic pe „Mai multe informații → Rulați oricum” sau creați-l singur.

<details>
<summary><b>Cum se verifică că exe a fost construit din acest cod</b></summary>

Fiecare versiune este construită de GitHub Actions de la sursă, iar GitHub semnează proveniența construcției:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

Suma de control SHA -256 se livrează lângă exe în fiecare lansare (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## Construiți din sursă

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

Compilatorul C# este livrat cu Windows - nimic de instalat.

| Fişier | Ce este înăuntru |
|---|---|
| `Flipt.cs` | Fereastră, plăci flip, cronometru, butoane |
| `flipt.ico` | Pictogramă: o grilă de 3×3 puncte care formează un F |
| `app.manifest` | Funcționează fără drepturi de administrator |
| `tools/readme/` | Generator de imagini README (`npm install && node build.mjs`) |

## Politica de semnare a codului

Semnarea codului gratuit oferită de [SignPath.io](https://signpath.io), certificat de către [Fundația SignPath](https://signpath.org).

- **Ce este semnat:** doar oficialul `Flipt.exe` pe care GitHub Actions îl construiește din acest depozit atunci când a `v*` eticheta este împinsă (vezi `.github/workflows/release.yml`). Construcțiile din furci, ramuri sau mașini locale nu sunt niciodată semnate.
- **Roluri în echipă:** committer, examinator și aprobator al fiecărei cereri de semnare — [@sailxx](https://github.com/sailxx). Este necesară autentificarea în doi factori pentru conturile GitHub și SignPath.
- **Confidențialitate:** acest program nu va transfera nicio informație către alte sisteme în rețea decât dacă este solicitat în mod specific de către utilizator sau persoana care îl instalează sau îl operează.
- **Verificare:** pe lângă semnătură, fiecare lansare conține un fișier SHA -256 și o atestare de proveniență a construcției GitHub (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## Licenţă

[MIT](LICENSE) © sailxx
