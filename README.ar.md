[English](README.md) · **العربية** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt - ساعة قلب ومؤقت تركيز لـ Windows على شاشة OLED سوداء نقية">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="تحميل Windows"></a>

</div>

<br>

تريد أن ترى الوقت كبيرًا وتحافظ على تركيزك - ولكن ساعة النظام صغيرة ومواقع الويب مليئة بالإعلانات. **Flipt** عبارة عن ساعة كبيرة قابلة للطي على شاشة سوداء نقية بالإضافة إلى مؤقت تركيز مدته 25 دقيقة. لا يوجد مثبت ولا شبكة ولا فوضى.

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="الميزات: ساعة قابلة للطي، مؤقت التركيز، OLED أسود، شاشة كاملة، الحد الأدنى، صغير الحجم">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 exe، 33 KB، 0 تبعيات، مؤقت 25 دقيقة">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="المفاتيح: شاشة كاملة F11، ساعة أو مؤقت M، بداية مسافة وإيقاف مؤقت، أسهم ±5 دقائق، إعادة تعيين R، H 12/24 ساعة، T دائمًا في الأعلى، Q إنهاء">

## ثَبَّتَ

1. تحميل [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) ووضعه في مجلد دائم، على سبيل المثال. `%LOCALAPPDATA%\Flipt`.
2. تشغيله. قم بتثبيته على قائمة البدء أو شريط المهام إذا أردت.

يتطلب Windows 10 أو 11: . إطار عمل NET 4.8 مدمج.

> قد يحذر Windows SmartScreen من ناشر غير معروف لأن الملف غير موقع بشهادة مدفوعة. انقر على "مزيد من المعلومات ← التشغيل على أي حال"، أو قم بإنشائه بنفسك.

<details>
<summary><b>كيفية التحقق من إنشاء ملف exe من هذا الرمز</b></summary>

يتم إنشاء كل إصدار بواسطة GitHub Actions من المصدر، ويوقع GitHub على مصدر البناء:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

يتم شحن المجموع الاختباري SHA -256 بجوار ملف exe في كل إصدار (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## البناء من المصدر

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

يأتي مترجم C# مزودًا بـ Windows - لا يوجد شيء للتثبيت.

| ملف | ماذا يوجد بالداخل |
|---|---|
| `Flipt.cs` | النافذة، والبلاط الوجه، والمؤقت، والأزرار |
| `flipt.ico` | الأيقونة: شبكة ذات 3 × 3 نقاط تشكل حرف F |
| `app.manifest` | يعمل بدون حقوق المسؤول |
| `tools/readme/` | مولد الصور README (`npm install && node build.mjs`) |

## سياسة توقيع الكود

توقيع رمز مجاني مقدم من [SignPath.io](https://signpath.io), شهادة بواسطة [مؤسسة مسار الإشارة](https://signpath.org).

- **ما تم التوقيع عليه:** الرسمي فقط `Flipt.exe` الذي يبنيه GitHub Actions من هذا المستودع عندما يكون a `v*` يتم دفع العلامة (انظر `.github/workflows/release.yml`). لا يتم التوقيع على الإطلاق على عمليات البناء من الشوكات أو الفروع أو الأجهزة المحلية.
- **أدوار الفريق:** الملتزم والمراجع والموافق على كل طلب توقيع — [@sailxx](https://github.com/sailxx). المصادقة الثنائية مطلوبة لحسابات GitHub وSignPath.
- **خصوصية:** لن يقوم هذا البرنامج بنقل أي معلومات إلى أنظمة شبكية أخرى ما لم يطلب ذلك المستخدم أو الشخص الذي يقوم بتثبيته أو تشغيله على وجه التحديد.
- **تَحَقّق:** إلى جانب التوقيع، يحمل كل إصدار ملف SHA -256 وشهادة مصدر البناء GitHub (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## رخصة

[MIT](LICENSE) © sailxx
