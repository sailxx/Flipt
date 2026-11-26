[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · **Bahasa Indonesia** · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt — jam flip dan pengatur waktu fokus untuk Windows pada layar OLED hitam murni">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Unduh untuk Windows"></a>

</div>

<br>

Anda ingin melihat waktu secara luas dan tetap fokus — namun jam sistemnya kecil dan situs web jamnya penuh dengan iklan. **Flipt** adalah jam flip besar pada layar hitam murni ditambah pengatur waktu fokus 25 menit. Tanpa penginstal, tanpa jaringan, tanpa kekacauan.

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Fitur: jam lipat, pengatur waktu fokus, OLED hitam, layar penuh, minimal, mungil">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 exe, 33 KB, 0 dependensi, pengatur waktu 25 menit">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Tombol: F11 layar penuh, M jam atau timer, Spasi mulai dan jeda, panah ±5 menit, R reset, H 12/24 jam, T selalu di atas, Q berhenti">

## Memasang

1. Unduh [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) dan meletakkannya di folder permanen, mis. `%LOCALAPPDATA%\Flipt`.
2. Jalankan. Sematkan ke Mulai atau bilah tugas jika Anda mau.

Membutuhkan Windows 10 atau 11: . Kerangka NET 4.8 sudah terpasang.

> Windows SmartScreen mungkin memperingatkan tentang penerbit yang tidak dikenal karena file tersebut tidak ditandatangani dengan sertifikat berbayar. Klik "Info lebih lanjut → Jalankan saja", atau buat sendiri.

<details>
<summary><b>Cara memverifikasi exe dibuat dari kode ini</b></summary>

Setiap rilis dibuat oleh GitHub Actions dari sumbernya, dan GitHub menandatangani asal pembuatannya:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

Checksum SHA -256 dikirimkan di sebelah exe di setiap rilis (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## Bangun dari sumber

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

Kompiler C# dikirimkan bersama Windows — tidak ada yang perlu diinstal.

| Mengajukan | Apa yang ada di dalamnya |
|---|---|
| `Flipt.cs` | Jendela, ubin lipat, pengatur waktu, tombol |
| `flipt.ico` | Ikon: kotak titik 3×3 yang membentuk huruf F |
| `app.manifest` | Berjalan tanpa hak admin |
| `tools/readme/` | pembuat gambar README (`npm install && node build.mjs`) |

## Kebijakan penandatanganan kode

Penandatanganan kode gratis disediakan oleh [SignPath.io](https://signpath.io), sertifikat oleh [Yayasan SignPath](https://signpath.org).

- **Apa yang ditandatangani:** hanya pejabatnya `Flipt.exe` yang GitHub Actions buat dari repositori ini ketika a `v*` tag didorong (lihat `.github/workflows/release.yml`). Pembuatan dari fork, cabang, atau mesin lokal tidak pernah ditandatangani.
- **Peran tim:** committer, reviewer dan pemberi persetujuan setiap permintaan penandatanganan — [@sailxx](https://github.com/sailxx). Otentikasi dua faktor diperlukan untuk akun GitHub dan SignPath.
- **Pribadi:** program ini tidak akan mentransfer informasi apa pun ke sistem jaringan lain kecuali diminta secara khusus oleh pengguna atau orang yang menginstal atau mengoperasikannya.
- **Verifikasi:** selain tanda tangan, setiap rilis membawa file SHA -256 dan pengesahan asal build GitHub (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## Lisensi

[MIT](LICENSE) © sailxx
