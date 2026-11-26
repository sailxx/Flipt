[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · **한국어** · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt — 순수한 검정색 OLED 화면에 있는 Windows용 플립 시계 및 포커스 타이머">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Windows용 다운로드"></a>

</div>

<br>

시간을 크게 보고 집중하고 싶지만 시스템 시계는 작고 시계 웹사이트에는 광고가 가득합니다. **Flipt** 25분 포커스 타이머가 포함된 새까만 화면의 대형 플립 시계입니다. 설치 프로그램도 없고, 네트워크도 없고, 복잡하지도 않습니다.

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="기능: 플립 시계, 포커스 타이머, OLED 검정, 전체 화면, 최소, 소형">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1개의 exe, 33개의 KB, 종속성 0개, 25분 타이머">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="키: F11 전체 화면, M 시계 또는 타이머, 스페이스 시작 및 일시 정지, 화살표 ±5분, R 재설정, H 12/24시간, T 항상 위에, Q 종료">

## 설치하다

1. 다운로드 [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) 영구 폴더에 넣으세요. `%LOCALAPPDATA%\Flipt`.
2. 실행하세요. 원하는 경우 시작 또는 작업 표시줄에 고정하세요.

Windows 10 또는 11 필요: . NET 프레임워크 4.8가 내장되어 있습니다.

> Windows SmartScreen은 파일이 유료 인증서로 서명되지 않았기 때문에 알 수 없는 게시자에 대해 경고할 수 있습니다. "추가 정보 → 어쨌든 실행"을 클릭하거나 직접 빌드하십시오.

<details>
<summary><b>이 코드에서 exe가 빌드되었는지 확인하는 방법</b></summary>

모든 릴리스는 소스에서 GitHub Actions에 의해 빌드되며 GitHub는 빌드 출처에 서명합니다.:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

SHA -256 체크섬은 모든 릴리스의 exe 옆에 제공됩니다. (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## 소스에서 빌드

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

C# 컴파일러는 Windows와 함께 제공되므로 설치할 필요가 없습니다.

| 파일 | 안에 무엇이 들어있나요? |
|---|---|
| `Flipt.cs` | 창문, 플립 타일, 타이머, 버튼 |
| `flipt.ico` | 아이콘: F를 형성하는 3×3 도트 그리드 |
| `app.manifest` | 관리자 권한 없이 실행됩니다 |
| `tools/readme/` | README 이미지 생성기 (`npm install && node build.mjs`) |

## 코드 서명 정책

무료 코드 서명 제공: [SignPath.io](https://signpath.io), 에 의한 인증서 [SignPath 재단](https://signpath.org).

- **서명된 내용:** 오직 공식 `Flipt.exe` GitHub Actions가 이 저장소에서 빌드되는 경우 `v*` 태그가 푸시되었습니다(참조: `.github/workflows/release.yml`). 포크, 분기 또는 로컬 컴퓨터의 빌드는 서명되지 않습니다.
- **팀 역할:** 모든 서명 요청의 커미터, 검토자 및 승인자 — [@sailxx](https://github.com/sailxx). GitHub 및 SignPath 계정에는 2단계 인증이 필요합니다.
- **은둔:** 이 프로그램은 사용자나 프로그램을 설치하거나 운영하는 사람이 특별히 요청하지 않는 한 어떤 정보도 다른 네트워크 시스템으로 전송하지 않습니다.
- **확인:** 서명 외에도 모든 릴리스에는 SHA -256 파일과 GitHub 빌드 출처 증명이 포함됩니다. (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## 특허

[MIT](LICENSE) © sailxx
