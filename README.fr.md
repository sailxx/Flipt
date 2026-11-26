[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · **Français** · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt — une horloge rabattable et une minuterie de mise au point pour le Windows sur un écran OLED noir pur">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Télécharger pour Windows"></a>

</div>

<br>

Vous voulez voir l’heure en grand et rester concentré, mais l’horloge système est minuscule et les sites Web d’horloge regorgent de publicités. **Flipt** est une grande horloge flip sur un écran noir pur plus une minuterie de mise au point de 25 minutes. Pas d'installateur, pas de réseau, pas d'encombrement.

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Caractéristiques : horloge rabattable, minuterie de mise au point, OLED noir, plein écran, minimal, minuscule">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 exe, 33 KB, 0 dépendances, minuterie de 25 minutes">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Touches : plein écran F11, horloge ou minuterie M, démarrage et pause de l&#x27;espace, flèches ±5 minutes, réinitialisation R, H 12/24 heures, T toujours au premier plan, Q quit">

## Installer

1. Télécharger [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) et placez-le dans un dossier permanent, par ex. `%LOCALAPPDATA%\Flipt`.
2. Exécutez-le. Épinglez-le sur Démarrer ou sur la barre des tâches si vous le souhaitez.

Nécessite Windows 10 ou 11 : . Le framework NET 4.8 est intégré.

> Windows SmartScreen peut avertir d'un éditeur inconnu car le fichier n'est pas signé avec un certificat payant. Cliquez sur "Plus d'informations → Exécuter quand même" ou créez-le vous-même.

<details>
<summary><b>Comment vérifier que l'exe a été construit à partir de ce code</b></summary>

Chaque version est construite par GitHub Actions à partir des sources, et GitHub signe la provenance de la construction.:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

La somme de contrôle SHA -256 est livrée à côté de l'exe dans chaque version (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## Construire à partir des sources

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

Le compilateur C# est livré avec Windows — rien à installer.

| Déposer | Qu'y a-t-il à l'intérieur |
|---|---|
| `Flipt.cs` | Fenêtre, tuiles rabattables, minuterie, boutons |
| `flipt.ico` | Icône : une grille de points 3×3 formant un F |
| `app.manifest` | Fonctionne sans droits d'administrateur |
| `tools/readme/` | Générateur d'images README (`npm install && node build.mjs`) |

## Politique de signature de code

Signature de code gratuite fournie par [SignPath.io](https://signpath.io), certificat par [Fondation SignPath](https://signpath.org).

- **Ce qui est signé:** seulement le fonctionnaire `Flipt.exe` que GitHub Actions construit à partir de ce référentiel lorsqu'un `v*` la balise est poussée (voir `.github/workflows/release.yml`). Les builds à partir de forks, de branches ou de machines locales ne sont jamais signés.
- **Rôles de l'équipe:** responsable, réviseur et approbateur de chaque demande de signature — [@sailxx](https://github.com/sailxx). Une authentification à deux facteurs est requise pour les comptes GitHub et SignPath.
- **Confidentialité:** ce programme ne transférera aucune information vers d'autres systèmes en réseau, sauf demande expresse de l'utilisateur ou de la personne qui l'installe ou l'utilise.
- **Vérification:** outre la signature, chaque version contient un fichier SHA -256 et une attestation de provenance de construction GitHub (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## Licence

[MIT](LICENSE) © sailxx
