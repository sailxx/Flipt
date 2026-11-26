[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · **Українська** · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt — перекидний годинник і таймер фокусування для Windows на чисто чорному екрані OLED">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Завантажити для Windows"></a>

</div>

<br>

Ви хочете бачити час великим і залишатися зосередженим, але системний годинник крихітний, а веб-сайти годинників повні реклами. **Flipt** це великий перекидний годинник на чисто чорному екрані та 25-хвилинний таймер фокусування. Ні інсталятора, ні мережі, ні безладу.

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Особливості: перекидний годинник, таймер фокусування, OLED чорний, повний екран, мінімальний, мініатюрний">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 exe, 33 KB, 0 залежностей, 25-хвилинний таймер">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Клавіші: F11 на повний екран, M годинник або таймер, пробіл, початок і пауза, стрілки ±5 хвилин, R скидання, H 12/24 години, T завжди вгорі, Q вихід">

## встановити

1. Завантажити [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) і помістіть його в постійну папку, напр. `%LOCALAPPDATA%\Flipt`.
2. Запустіть його. Закріпіть його на «Пуску» або на панелі завдань, якщо хочете.

Потрібен Windows 10 або 11: . NET Framework 4.8 вбудовано.

> Windows SmartScreen може попередити про невідомого видавця, оскільки файл не підписаний платним сертифікатом. Натисніть «Більше інформації → Все одно запустити» або створіть його самостійно.

<details>
<summary><b>Як перевірити, чи exe створено з цього коду</b></summary>

Кожен випуск створено GitHub Actions із джерела, а GitHub підписує походження збірки:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

Контрольна сума SHA -256 постачається поруч із exe у кожному випуску (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## Збірка з джерела

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

Компілятор C# постачається разом із Windows — нічого не потрібно встановлювати.

| Файл | Що всередині |
|---|---|
| `Flipt.cs` | Вікно, фліп плитки, таймер, кнопки |
| `flipt.ico` | Піктограма: точкова сітка 3×3, що утворює букву F |
| `app.manifest` | Працює без прав адміністратора |
| `tools/readme/` | Генератор зображень README (`npm install && node build.mjs`) |

## Політика підписання коду

Безкоштовне підписання коду надається [SignPath.io](https://signpath.io), сертифікат по [Фонд SignPath](https://signpath.org).

- **Що підписане:** тільки офіційна `Flipt.exe` що GitHub Actions будує з цього репозиторію, коли a `v*` тег натискається (див `.github/workflows/release.yml`). Збірки з розгалужень, гілок або локальних машин ніколи не підписуються.
- **Командні ролі:** комітер, рецензент і схвалювач кожного запиту на підписання — [@sailxx](https://github.com/sailxx). Для облікових записів GitHub і SignPath потрібна двофакторна автентифікація.
- **Конфіденційність:** ця програма не передаватиме жодної інформації в інші мережеві системи, якщо тільки це не вимагається користувачем або особою, яка її встановлює чи керує нею.
- **Перевірка:** окрім підпису, кожен випуск містить файл SHA -256 і атестацію походження збірки GitHub (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## Ліцензія

[MIT](LICENSE) © sailxx
