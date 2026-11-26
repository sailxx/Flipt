[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt — 純黑色 OLED 螢幕上的 Windows 翻轉時鐘與對焦計時器">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="下載Windows"></a>

</div>

<br>

您希望看到時間並保持專注，但係統時鐘很小，而且時鐘網站上充滿了廣告。 **Flipt** 是一個純黑螢幕上的大型翻轉時鐘加上25分鐘的對焦定時器。沒有安裝程序，沒有網絡，沒有混亂。

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="特點：翻轉時鐘，對焦定時器，OLED 黑色，全屏，最小，微型">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 個 exe、33 KB 、0 個相依性、25 分鐘計時器">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="按鍵：F11全螢幕、M時鐘或定時器、空白開始和暫停、箭頭±5分鐘、R重置、H 12/24小時、T始終在最上方、Q退出">

## 安裝

1. 下載 [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) 並將其放入永久資料夾中，例如 `%LOCALAPPDATA%\Flipt`.
2. 運行它。如果您願意，請將其固定到「開始」或工作列。

需要 Windows 10 或 11： 。內建NET框架4.8。

> Windows SmartScreen 可能會警告未知發布者，因為該文件未使用付費憑證進行簽署。按一下“更多資訊→仍運行”，或自行建置。

<details>
<summary><b>如何驗證 exe 是從此程式碼建置的</b></summary>

每個版本均由 GitHub Actions 從原始碼構建，GitHub 簽署構建來源:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

SHA -256 校驗和在每個版本中都附在 exe 旁邊 (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## 從原始碼構建

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

C# 編譯器隨附 Windows — 無需安裝。

| 文件 | 裡面有什麼 |
|---|---|
| `Flipt.cs` | 視窗、翻轉圖塊、計時器、按鈕 |
| `flipt.ico` | 圖示：形成 F 的 3×3 點網格 |
| `app.manifest` | 無需管理員權限即可運行 |
| `tools/readme/` | README 影像產生器 (`npm install && node build.mjs`) |

## 代碼簽名政策

免費代碼簽名由 [簽章路徑io](https://signpath.io), 證書由 [標誌路徑基金會](https://signpath.org).

- **簽署了什麼:** 只有官方 `Flipt.exe` 當 GitHub Actions 從此儲存庫建置時 `v*` 標籤被推送（參見 `.github/workflows/release.yml`)。來自分叉、分支或本機的建置永遠不會被簽署。
- **團隊角色:** 每個簽名請求的提交者、審核者和批准者 — [@sailxx](https://github.com/sailxx)。 GitHub 和 SignPath 帳戶需要兩步驟身份驗證。
- **隱私:** 除非使用者或安裝或操作程式的人員明確要求，否則程式不會將任何資訊傳輸到其他網路系統。
- **確認:** 除了簽名之外，每個版本都帶有 SHA -256 檔案和 GitHub 建置來源證明 (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## 執照

[MIT](LICENSE) © sailxx
