[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · **Gaeilge** · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt - clog smeach agus lasc ama fócais do Windows ar scáileán OLED íon dubh">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Íoslódáil bileog eolais Windows"></a>

</div>

<br>

Ba mhaith leat an t-am a fheiceáil mór agus fanacht dírithe - ach tá clog an chórais beag bídeach agus tá suíomhanna gréasáin clog lán fógraí. **Flipt** is clog mór smeach é ar scáileán dubh íon chomh maith le lasc ama fócais 25 nóiméad. Gan suiteálaí, gan líonra, gan aon tranglam.

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Gnéithe: clog smeach, lasc ama fócais, OLED dubh, scáileán iomlán, íosta, beag bídeach">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 exe, 33 KB , 0 spleáchas, lasc ama 25 nóiméad">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Eochracha: F11 lánscáileán, M clog nó lasc ama, Tús agus sos spáis, saigheada ±5 nóiméad, athshocrú R, H 12/24 uair an chloig, T i gcónaí ar an mbarr, scor Q">

## Suiteáil

1. Íosluchtaigh [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) agus é a chur i bhfillteán buan, e.g. `%LOCALAPPDATA%\Flipt`.
2. Rith sé. Pineáil chuig Tosaigh nó an tascbharra é más mian leat.

Éilíonn Windows 10 nó 11: . Creat NET Tá 4.8 tógtha isteach.

> Féadfaidh Windows SmartScreen rabhadh a thabhairt faoi fhoilsitheoir anaithnid toisc nach bhfuil an comhad sínithe le teastas íoctha. Cliceáil "Tuilleadh eolais → Rith ar aon nós", nó tóg tú féin é.

<details>
<summary><b>Conas a fhíorú gur tógadh an exe ón gcód seo</b></summary>

Tógann GitHub Actions gach scaoileadh ón bhfoinse, agus síníonn GitHub an bunáit thógála:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

Na longa seiceála SHA -256 in aice leis an exe i ngach scaoileadh (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## Tógáil ón bhfoinse

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

An tiomsaitheoir C # long le Windows - rud ar bith le suiteáil.

| Comhad | Cad atá istigh |
|---|---|
| `Flipt.cs` | Fuinneog, smeach tíleanna, lasc ama, cnaipí |
| `flipt.ico` | Deilbhín: eangach poncanna 3×3 a fhoirmíonn F |
| `app.manifest` | Ritheann sé gan cearta riaracháin |
| `tools/readme/` | README gineadóir íomhá (`npm install && node build.mjs`) |

## Beartas sínithe cóid

Síniú cód saor in aisce arna sholáthar ag [ComharthaPath.io](https://signpath.io), deimhniú le [Fondúireacht SignPath](https://signpath.org).

- **Cad atá sínithe:** ach an t-oifigeach `Flipt.exe` a thógann GitHub Actions ón stór seo nuair a `v*` tá clib á bhrú (féach `.github/workflows/release.yml`). Ní shínítear riamh foirgnimh as forcanna, brainsí nó meaisíní áitiúla.
- **Róil foirne:** coiste, athbhreithneoir agus formheastóir gach iarratais sínithe — [@sailxx](https://github.com/sailxx). Tá fíordheimhniú dhá fhachtóir riachtanach do na cuntais GitHub agus SignPath.
- **Príobháideacht:** ní aistreoidh an clár seo aon fhaisnéis go córais líonraithe eile mura n-iarrann an t-úsáideoir nó an duine a shuiteáil nó a oibríonn é go sonrach é.
- **Fíorú:** seachas an síniú, tá comhad SHA -256 agus fianú foinse tógála GitHub ag gabháil le gach eisiúint (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## Ceadúnas

[MIT](LICENSE) © sailxx
