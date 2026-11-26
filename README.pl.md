[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Polski** · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt — odwracany zegar i timer ustawiania ostrości dla Windows na całkowicie czarnym ekranie OLED">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Pobierz dla Windows"></a>

</div>

<br>

Chcesz widzieć dokładny czas i zachować koncentrację, ale zegar systemowy jest mały, a strony internetowe z zegarami są pełne reklam. **Flipt** to duży, obracany zegar z całkowicie czarnym ekranem i 25-minutowym timerem ustawiania ostrości. Bez instalatora, bez sieci i bez bałaganu.

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Funkcje: zegar z klapką, timer ustawiania ostrości, OLED czarny, pełny ekran, minimalny, mały">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 exe, 33 KB, 0 zależności, licznik czasu 25 minut">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Klawisze: F11 pełny ekran, M zegar lub timer, Start i pauza spacji, strzałki ± 5 minut, R reset, H 12/24 godziny, T zawsze na wierzchu, Q wyjdź">

## Zainstalować

1. Pobierać [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) i umieść go w folderze stałym, np. `%LOCALAPPDATA%\Flipt`.
2. Uruchom to. Przypnij go do Startu lub paska zadań, jeśli chcesz.

Wymaga Windows 10 lub 11: . NET Framework 4.8 jest wbudowany.

> Windows SmartScreen może ostrzegać o nieznanym wydawcy, ponieważ plik nie jest podpisany płatnym certyfikatem. Kliknij „Więcej informacji → Uruchom mimo to” lub zbuduj go samodzielnie.

<details>
<summary><b>Jak sprawdzić, czy plik exe został zbudowany z tego kodu</b></summary>

Każde wydanie jest budowane przez GitHub Actions ze źródła, a GitHub podpisuje pochodzenie kompilacji:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

Suma kontrolna SHA -256 jest dostarczana obok pliku exe w każdym wydaniu (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## Kompiluj ze źródła

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

Kompilator C# jest dostarczany z Windows — nie trzeba nic instalować.

| Plik | Co jest w środku |
|---|---|
| `Flipt.cs` | Okno, odwracanie płytek, timer, przyciski |
| `flipt.ico` | Ikona: siatka 3×3 punkty tworząca literę F |
| `app.manifest` | Działa bez uprawnień administratora |
| `tools/readme/` | Generator obrazu README (`npm install && node build.mjs`) |

## Polityka podpisywania kodu

Bezpłatne podpisywanie kodu zapewniane przez [SignPath.io](https://signpath.io), certyfikat wg [Fundacja SignPath](https://signpath.org).

- **Co jest podpisane:** tylko urzędnik `Flipt.exe` który GitHub Actions buduje z tego repozytorium, gdy a `v*` znacznik jest wciśnięty (patrz `.github/workflows/release.yml`). Kompilacje z rozwidleń, gałęzi lub maszyn lokalnych nigdy nie są podpisywane.
- **Role zespołowe:** osoba zatwierdzająca, recenzent i osoba zatwierdzająca każdą prośbę o podpisanie — [@sailxx](https://github.com/sailxx). W przypadku kont GitHub i SignPath wymagane jest uwierzytelnianie dwuskładnikowe.
- **Prywatność:** ten program nie będzie przesyłał żadnych informacji do innych systemów sieciowych, chyba że wyraźnie o to poprosi użytkownik lub osoba instalująca lub obsługująca ten program.
- **Weryfikacja:** oprócz podpisu każde wydanie zawiera plik SHA -256 i poświadczenie pochodzenia wersji GitHub (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## Licencja

[MIT](LICENSE) © sailxx
