[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · **اردو** · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt — خالص سیاہ OLED اسکرین پر Windows کے لیے ایک پلٹائیں گھڑی اور فوکس ٹائمر">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Windows کے لیے ڈاؤن لوڈ کریں۔"></a>

</div>

<br>

آپ وقت کو بڑا دیکھنا چاہتے ہیں اور مرکوز رہنا چاہتے ہیں — لیکن سسٹم کی گھڑی چھوٹی ہے اور گھڑی کی ویب سائٹس اشتہارات سے بھری ہوئی ہیں۔ **Flipt** خالص سیاہ اسکرین پر ایک بڑی فلپ کلاک کے علاوہ 25 منٹ کا فوکس ٹائمر ہے۔ کوئی انسٹالر، کوئی نیٹ ورک، کوئی بے ترتیبی نہیں۔

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="خصوصیات: فلپ کلاک، فوکس ٹائمر، OLED بلیک، فل سکرین، کم سے کم، چھوٹا">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 exe، 33 KB، 0 انحصار، 25 منٹ کا ٹائمر">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="کلیدیں: F11 فل سکرین، M گھڑی یا ٹائمر، اسپیس اسٹارٹ اور پاز، تیر ±5 منٹ، R ری سیٹ، H 12/24 گھنٹے، T ہمیشہ اوپر، Q چھوڑیں">

## انسٹال کریں۔

1. ڈاؤن لوڈ کریں۔ [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) اور اسے مستقل فولڈر میں ڈالیں، جیسے `%LOCALAPPDATA%\Flipt`.
2. اسے چلائیں۔ اگر آپ چاہیں تو اسے اسٹارٹ یا ٹاسک بار میں پن کریں۔

Windows 10 یا 11 کی ضرورت ہے: . NET فریم ورک 4.8 بلٹ ان ہے۔

> Windows SmartScreen کسی نامعلوم پبلشر کے بارے میں خبردار کر سکتا ہے کیونکہ فائل پر ادا شدہ سرٹیفکیٹ کے ساتھ دستخط نہیں ہے۔ "مزید معلومات → ویسے بھی چلائیں" پر کلک کریں، یا اسے خود بنائیں۔

<details>
<summary><b>اس کوڈ سے exe کی تعمیر کی تصدیق کیسے کی جائے۔</b></summary>

ہر ریلیز ماخذ سے GitHub Actions کی طرف سے بنایا گیا ہے، اور GitHub تعمیر کی نشاندہی کرتا ہے:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

SHA -256 چیکسم ہر ریلیز میں exe کے ساتھ بھیجتا ہے۔ (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## ماخذ سے بنائیں

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

C# کمپائلر Windows کے ساتھ بھیجتا ہے — انسٹال کرنے کے لیے کچھ نہیں ہے۔

| فائل | اندر کیا ہے۔ |
|---|---|
| `Flipt.cs` | ونڈو، فلپ ٹائلیں، ٹائمر، بٹن |
| `flipt.ico` | آئیکن: ایک 3×3 ڈاٹ گرڈ ایک F تشکیل دیتا ہے۔ |
| `app.manifest` | منتظم کے حقوق کے بغیر چلتا ہے۔ |
| `tools/readme/` | README امیج جنریٹر (`npm install && node build.mjs`) |

## کوڈ پر دستخط کرنے کی پالیسی

مفت کوڈ پر دستخط کی طرف سے فراہم کی [SignPath.io](https://signpath.io), کی طرف سے سرٹیفکیٹ [سائن پاتھ فاؤنڈیشن](https://signpath.org).

- **جس پر دستخط کیے گئے ہیں۔:** صرف اہلکار `Flipt.exe` کہ GitHub Actions اس ذخیرہ سے بنتا ہے جب a `v*` ٹیگ کو دھکیل دیا گیا ہے (دیکھیں۔ `.github/workflows/release.yml`). کانٹے، شاخوں یا مقامی مشینوں سے بننے والی تعمیرات پر کبھی دستخط نہیں کیے جاتے۔
- **ٹیم کے کردار:** دستخط کرنے والی ہر درخواست کا مرتکب، جائزہ لینے والا اور منظور کنندہ — [@sailxx](https://github.com/sailxx). GitHub اور SignPath اکاؤنٹس کے لیے دو عنصر کی توثیق درکار ہے۔
- **رازداری:** یہ پروگرام کسی بھی معلومات کو دوسرے نیٹ ورکڈ سسٹم میں منتقل نہیں کرے گا جب تک کہ صارف یا اسے انسٹال کرنے یا چلانے والے شخص کی طرف سے خاص طور پر درخواست نہ کی جائے۔
- **تصدیق:** دستخط کے علاوہ، ہر ریلیز میں ایک SHA-256 فائل اور GitHub کی تعمیر کی تصدیق ہوتی ہے (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## لائسنس

[MIT](LICENSE) © sailxx
