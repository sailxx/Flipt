[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · **Italiano** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt: orologio a fogli mobili e timer di messa a fuoco per Windows su uno schermo OLED nero puro">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Scarica per Windows"></a>

</div>

<br>

Vuoi vedere l'ora in grande e rimanere concentrato, ma l'orologio di sistema è piccolo e i siti web degli orologi sono pieni di pubblicità. **Flipt** è un grande orologio a fogli mobili su uno schermo nero puro più un timer di messa a fuoco di 25 minuti. Nessun programma di installazione, nessuna rete, nessun disordine.

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Caratteristiche: orologio a fogli mobili, timer di messa a fuoco, OLED nero, schermo intero, minimo, minuscolo">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 exe, 33 KB, 0 dipendenze, timer da 25 minuti">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Tasti: F11 schermo intero, M orologio o timer, Spazio avvio e pausa, frecce ±5 minuti, R reset, H 12/24 ore, T sempre in alto, Q esci">

## Installare

1. Scaricamento [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) e inserirlo in una cartella permanente, ad es. `%LOCALAPPDATA%\Flipt`.
2. Eseguilo. Aggiungilo a Start o alla barra delle applicazioni, se preferisci.

Richiede Windows 10 o 11: . NET La struttura 4.8 è integrata.

> Windows SmartScreen potrebbe avvisare di un editore sconosciuto perché il file non è firmato con un certificato a pagamento. Fai clic su "Ulteriori informazioni → Esegui comunque" o crealo tu stesso.

<details>
<summary><b>Come verificare che l'exe sia stato creato da questo codice</b></summary>

Ogni versione è creata da GitHub Actions dal sorgente e GitHub firma la provenienza della build:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

Il checksum SHA -256 viene fornito accanto all'exe in ogni versione (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## Costruisci dalla fonte

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

Il compilatore C# viene fornito con Windows: niente da installare.

| File | Cosa c'è dentro |
|---|---|
| `Flipt.cs` | Finestra, riquadri ruotabili, timer, pulsanti |
| `flipt.ico` | Icona: una griglia di punti 3×3 che forma una F |
| `app.manifest` | Funziona senza diritti di amministratore |
| `tools/readme/` | Generatore di immagini README (`npm install && node build.mjs`) |

## Politica di firma del codice

Firma del codice gratuita fornita da [SignPath.io](https://signpath.io), certificato di [Fondazione SignPath](https://signpath.org).

- **Cosa è firmato:** solo quello ufficiale `Flipt.exe` che GitHub Actions crea da questo repository quando a `v*` il tag viene spinto (vedi `.github/workflows/release.yml`). Le build da fork, rami o macchine locali non vengono mai firmate.
- **Ruoli della squadra:** committer, revisore e approvatore di ogni richiesta di firma — [@sailxx](https://github.com/sailxx). Per gli account GitHub e SignPath è richiesta l'autenticazione a due fattori.
- **Privacy:** questo programma non trasferirà alcuna informazione ad altri sistemi in rete se non espressamente richiesto dall'utente o dalla persona che lo installa o lo utilizza.
- **Verifica:** oltre alla firma, ogni versione riporta un file SHA -256 e un'attestazione di provenienza della costruzione GitHub (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## Licenza

[MIT](LICENSE) © sailxx
