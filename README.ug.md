[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · **ئۇيغۇرچە** · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt - ساپ قارا OLED ئېكرانىدىكى Windows نىڭ چاقماق سائەت ۋە فوكۇس توغرىلاش ۋاقتى">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Windows نى چۈشۈرۈڭ"></a>

</div>

<br>

سىز ۋاقىتنى چوڭ كۆرۈپ ، زېھنىڭىزنى مەركەزلەشتۈرمەكچى بولىسىز - ئەمما سىستېما سائىتى كىچىك ، سائەت تور بېكەتلىرى ئېلانلار بىلەن تولغان. **Flipt** ساپ قارا ئېكراندىكى 25 مىنۇتلۇق فوكۇس توغرىلاش ۋاقتىدىكى چوڭ چاقماق سائەت. ئورناتقۇچى يوق ، تورمۇ يوق ، قالايمىقانچىلىقمۇ يوق.

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="ئالاھىدىلىكى: چاقماق سائەت ، فوكۇس توغرىلاش ۋاقتى ، OLED قارا ، پۈتۈن ئېكران ، ئەڭ كىچىك ، كىچىك">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 exe ، 33 KB ، 0 بېقىنىشچانلىقى ، 25 مىنۇتلۇق ۋاقىت">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="ئاچقۇچ: F11 تولۇق ئېكران ، M سائەت ياكى ۋاقىت ، بوشلۇق باشلاش ۋە توختىتىش ، ئوقلار ± 5 مىنۇت ، R ئەسلىگە كەلتۈرۈش ، H 12/24 سائەت ، T ھەمىشە ئۈستىدە ، Q چېكىنىش">

## قاچىلاش

1. چۈشۈرۈش [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) ھەمدە ئۇنى مەڭگۈلۈك ھۆججەت قىسقۇچقا قويۇڭ. `%LOCALAPPDATA%\Flipt`.
2. ئۇنى ئىجرا قىلىڭ. ياقتۇرسىڭىز ئۇنى باشلاش ياكى ۋەزىپە بالدىقىغا باغلاڭ.

Windows 10 ياكى 11 نى تەلەپ قىلىدۇ :. NET Framework 4.8 قۇرۇلدى.

> Windows SmartScreen نامەلۇم نەشرىيات ھەققىدە ئاگاھلاندۇرۇشى مۇمكىن ، چۈنكى ھۆججەتكە ھەقلىق گۇۋاھنامە ئىمزالانمىغان. «تېخىمۇ كۆپ ئۇچۇر way قانداقلا بولمىسۇن ئىجرا» نى چېكىڭ ياكى ئۆزىڭىز قۇرۇڭ.

<details>
<summary><b>Exe نى قانداق دەلىللەش بۇ كودتىن ياسالغان</b></summary>

ھەر بىر ئېلاننى مەنبەدىن GitHub Actions قۇرغان ، GitHub بولسا قۇرۇلۇش ئىسپاتلىرىغا ئىمزا قويغان:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

ھەر قېتىملىق تارقىتىلغاندا SHA -256 تەكشۈرۈش پاراخوتى exe نىڭ يېنىدا (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## مەنبەدىن قۇرۇش

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

C # تۈزگۈچى Windows بىلەن توشۇلىدۇ - ئورنىتىشقا بولمايدۇ.

| ھۆججەت | ئىچىدە نېمە بار |
|---|---|
| `Flipt.cs` | كۆزنەك ، چاقماق كاھىش ، ۋاقىت ، كۇنۇپكا |
| `flipt.ico` | سىنبەلگە: F شەكىللەندۈرىدىغان 3 × 3 چېكىتلىك تور |
| `app.manifest` | باشقۇرغۇچى ھوقۇقى يوق ئىجرا بولىدۇ |
| `tools/readme/` | README رەسىم ھاسىللىغۇچ (`npm install && node build.mjs`) |

## كود ئىمزالاش سىياسىتى

تەمىنلىگەن ھەقسىز كود ئىمزالاش [SignPath.io](https://signpath.io), گۇۋاھنامە [SignPath Foundation](https://signpath.org).

- **ئىمزا قويۇلغان نەرسە:** پەقەت ئەمەلدار `Flipt.exe` GitHub Actions بولسا بۇ ئامباردىن ئا `v*` بەلگە ئىتتىرىلىدۇ (قاراڭ `.github/workflows/release.yml`). شاخ ، شاخ ياكى يەرلىك ماشىنىلاردىن ياسالغان بىنالار ئەزەلدىن ئىمزا قويۇلمايدۇ.
- **گۇرۇپپا رولى:** ھەر بىر ئىمزا قويۇش تەلىپىنى تەستىقلىغۇچى ، تەكشۈرگۈچى ۋە تەستىقلىغۇچى — [@sailxx](https://github.com/sailxx). GitHub ۋە SignPath ھېساباتى ئۈچۈن ئىككى ئامىللىق دەلىللەش تەلەپ قىلىنىدۇ.
- **مەخپىيەتلىك:** ئىشلەتكۈچى ياكى ئۇنى ئورناتقان ياكى مەشغۇلات قىلىۋاتقان كىشى ئالاھىدە تەلەپ قىلمىسىلا ، بۇ پروگرامما باشقا تور سىستېمىلىرىغا ھېچقانداق ئۇچۇر يەتكۈزمەيدۇ.
- **دەلىللەش:** ئىمزادىن باشقا ، ھەر بىر تارقىتىلغاندا SHA -256 ھۆججىتى ۋە GitHub قۇرۇلغان ئىسپات ئىسپاتلىرى بار. (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## ئىجازەتنامە

[MIT](LICENSE) © sailxx
