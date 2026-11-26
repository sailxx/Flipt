[English](README.md) · [العربية](README.ar.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt — 纯黑色 OLED 屏幕上的 Windows 翻转时钟和对焦计时器">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="下载Windows"></a>

</div>

<br>

您希望看到时间并保持专注，但系统时钟很小，而且时钟网站上充满了广告。 **Flipt** 是一个纯黑屏幕上的大型翻转时钟加上25分钟的对焦定时器。没有安装程序，没有网络，没有混乱。

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="特点：翻转时钟，对焦定时器，OLED 黑色，全屏，最小，微型">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 个 exe、33 KB 、0 个依赖项、25 分钟计时器">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="按键：F11全屏、M时钟或定时器、空格开始和暂停、箭头±5分钟、R重置、H 12/24小时、T始终在最上面、Q退出">

## 安装

1. 下载 [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) 并将其放入永久文件夹中，例如 `%LOCALAPPDATA%\Flipt`.
2. 运行它。如果您愿意，请将其固定到“开始”或任务栏。

需要 Windows 10 或 11： 。内置NET框架4.8。

> Windows SmartScreen 可能会警告未知发布者，因为该文件未使用付费证书进行签名。单击“更多信息→仍运行”，或自行构建。

<details>
<summary><b>如何验证 exe 是从此代码构建的</b></summary>

每个版本均由 GitHub Actions 从源代码构建，GitHub 签署构建来源:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

SHA -256 校验和在每个版本中都附在 exe 旁边 (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## 从源代码构建

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

C# 编译器附带 Windows — 无需安装。

| 文件 | 里面有什么 |
|---|---|
| `Flipt.cs` | 窗口、翻转图块、计时器、按钮 |
| `flipt.ico` | 图标：形成 F 的 3×3 点网格 |
| `app.manifest` | 无需管理员权限即可运行 |
| `tools/readme/` | README 图像生成器 (`npm install && node build.mjs`) |

## 代码签名政策

免费代码签名由 [签名路径io](https://signpath.io), 证书由 [标志路径基金会](https://signpath.org).

- **签署了什么:** 只有官方 `Flipt.exe` 当 GitHub Actions 从此存储库构建时 `v*` 标签被推送（参见 `.github/workflows/release.yml`)。来自分叉、分支或本地机器的构建永远不会被签名。
- **团队角色:** 每个签名请求的提交者、审核者和批准者 — [@sailxx](https://github.com/sailxx)。 GitHub 和 SignPath 帐户需要两步身份验证。
- **隐私:** 除非用户或安装或操作该程序的人员明确要求，否则该程序不会将任何信息传输到其他网络系统。
- **确认:** 除了签名之外，每个版本都带有 SHA -256 文件和 GitHub 构建来源证明 (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## 执照

[MIT](LICENSE) © sailxx
