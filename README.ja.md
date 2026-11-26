[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · **日本語** · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt — ピュアブラックの OLED 画面上の Windows 用フリップクロックとフォーカスタイマー">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Windows用ダウンロード"></a>

</div>

<br>

時間を大きく見て集中力を維持したいのですが、システム時計は小さく、時計の Web サイトは広告でいっぱいです。 **Flipt** は、真っ黒な画面上の大きなフリップ時計と 25 分のフォーカス タイマーです。インストーラーもネットワークも煩雑なものもありません。

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="機能: フリップクロック、フォーカスタイマー、OLED ブラック、フルスクリーン、ミニマル、タイニー">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 exe、33 KB 、0 依存関係、25 分のタイマー">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="キー: F11 フルスクリーン、M 時計またはタイマー、スペースの開始と一時停止、矢印 ±5 分、R リセット、H 12/24 時間、T 常に上部、Q 終了">

## インストール

1. ダウンロード [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) そしてそれを永続的なフォルダーに置きます。 `%LOCALAPPDATA%\Flipt`.
2. 実行してください。必要に応じて、スタートまたはタスクバーにピン留めします。

Windows 10 または 11: が必要です。 NET フレームワーク 4.8 が組み込まれています。

> Windows SmartScreen は、ファイルが有料の証明書で署名されていないため、不明な発行者について警告する場合があります。 「詳細 → とにかく実行」をクリックするか、自分でビルドします。

<details>
<summary><b>exe がこのコードからビルドされたことを確認する方法</b></summary>

すべてのリリースは GitHub Actions によってソースからビルドされ、GitHub がビルドの出所に署名します。:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

SHA -256 チェックサムは、すべてのリリースで exe の隣に同梱されます。 (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## ソースからビルドする

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

C# コンパイラは Windows に同梱されており、インストールする必要はありません。

| ファイル | 中には何が入っているのか |
|---|---|
| `Flipt.cs` | ウィンドウ、フリップタイル、タイマー、ボタン |
| `flipt.ico` | アイコン: F を形成する 3×3 ドット グリッド |
| `app.manifest` | 管理者権限なしで実行されます |
| `tools/readme/` | README画像生成器 (`npm install && node build.mjs`) |

## コード署名ポリシー

無料のコード署名が提供される [SignPath.io](https://signpath.io), による証明書 [サインパス財団](https://signpath.org).

- **署名されているもの:** 公式のみ `Flipt.exe` GitHub Actions は、次のときにこのリポジトリからビルドします。 `v*` タグがプッシュされます (を参照) `.github/workflows/release.yml`)。フォーク、ブランチ、またはローカル マシンからのビルドは署名されません。
- **チームの役割:** すべての署名リクエストのコミッター、レビューアー、承認者 — [@sailxx](https://github.com/sailxx)。 GitHub アカウントと SignPath アカウントには 2 要素認証が必要です。
- **プライバシー:** このプログラムは、ユーザーまたはインストールまたは操作する人によって特に要求されない限り、他のネットワーク システムに情報を転送しません。
- **検証:** 署名に加えて、すべてのリリースには SHA -256 ファイルと GitHub ビルド来歴証明書が含まれています。 (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## ライセンス

[MIT](LICENSE) © sailxx
