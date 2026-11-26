[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **Čeština** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt — překlápěcí hodiny a časovač ostření pro Windows na čistě černé obrazovce OLED">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Stáhnout pro Windows"></a>

</div>

<br>

Chcete vidět čas a zůstat soustředěný – ale systémové hodiny jsou malé a webové stránky s hodinami jsou plné reklam. **Flipt** jsou velké výklopné hodiny na čistě černé obrazovce plus 25minutový časovač ostření. Žádný instalátor, žádná síť, žádný nepořádek.

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Funkce: překlápěcí hodiny, časovač ostření, OLED černá, celá obrazovka, minimální, malý">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 exe, 33 KB, 0 závislostí, 25minutový časovač">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Klávesy: F11 celá obrazovka, M hodiny nebo časovač, mezerník start a pauza, šipky ±5 minut, R reset, H 12/24 hodin, T vždy nahoře, Q quit">

## Instalovat

1. Stáhnout [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) a vložte jej do trvalé složky, např. `%LOCALAPPDATA%\Flipt`.
2. Spusťte to. Připněte jej na Start nebo na hlavní panel, chcete-li.

Vyžaduje Windows 10 nebo 11: . NET Framework 4.8 je vestavěný.

> Windows SmartScreen může varovat před neznámým vydavatelem, protože soubor není podepsán placeným certifikátem. Klikněte na „Další informace → Přesto spustit“ nebo si jej vytvořte sami.

<details>
<summary><b>Jak ověřit, že exe byl vytvořen z tohoto kódu</b></summary>

Každá verze je sestavena GitHub Actions ze zdroje a GitHub podepisuje původ sestavení:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

Kontrolní součet SHA -256 se dodává vedle exe v každém vydání (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## Sestavte ze zdroje

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

Kompilátor C# se dodává se Windows – není třeba nic instalovat.

| Soubor | Co je uvnitř |
|---|---|
| `Flipt.cs` | Okno, překlápěcí dlaždice, časovač, tlačítka |
| `flipt.ico` | Ikona: mřížka 3×3 bodů tvořící F |
| `app.manifest` | Běží bez administrátorských práv |
| `tools/readme/` | Generátor obrázků README (`npm install && node build.mjs`) |

## Zásady podepisování kódu

Bezplatné podepisování kódu poskytuje [SignPath.io](https://signpath.io), certifikát od [Nadace SignPath](https://signpath.org).

- **Co je podepsáno:** pouze úředník `Flipt.exe` které GitHub Actions sestaví z tohoto úložiště, když a `v*` značka je tlačena (viz `.github/workflows/release.yml`). Sestavení z fork, poboček nebo místních strojů se nikdy nepodepisují.
- **Týmové role:** zadavatel, kontrolor a schvalovatel každé žádosti o podpis — [@sailxx](https://github.com/sailxx). Pro účty GitHub a SignPath je vyžadována dvoufaktorová autentizace.
- **Soukromí:** tento program nepřenese žádné informace do jiných síťových systémů, pokud si to uživatel nebo osoba, která jej instaluje nebo obsluhuje, výslovně nevyžádá.
- **Ověření:** kromě podpisu nese každé vydání soubor SHA -256 a osvědčení o původu sestavení GitHub (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## Licence

[MIT](LICENSE) © sailxx
