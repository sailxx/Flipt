[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · **Español** · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Flipt: un reloj giratorio y un temporizador de enfoque para Windows en una pantalla OLED en negro puro">

<a href="https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe"><img src="assets/readme/cta-en.svg" height="52" alt="Descargar para Windows"></a>

</div>

<br>

Quiere ver la hora en grande y mantenerse concentrado, pero el reloj del sistema es pequeño y los sitios web de relojes están llenos de anuncios. **Flipt** Es un gran reloj giratorio en una pantalla completamente negra más un temporizador de enfoque de 25 minutos. Sin instalador, sin red, sin desorden.

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Características: reloj plegable, temporizador de enfoque, OLED negro, pantalla completa, mínimo, pequeño">

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="1 exe, 33 KB, 0 dependencias, temporizador de 25 minutos">

<br>

<img src="assets/readme/keys-en.svg" width="100%" alt="Teclas: F11 pantalla completa, M reloj o temporizador, Espacio inicio y pausa, flechas ±5 minutos, R restablecer, H 12/24 horas, T siempre arriba, Q salir">

## Instalar

1. Descargar [`Flipt.exe`](https://github.com/sailxx/Flipt/releases/latest/download/Flipt.exe) y ponerlo en una carpeta permanente, p.e. `%LOCALAPPDATA%\Flipt`.
2. Ejecútelo. Anclelo a Inicio o a la barra de tareas si lo desea.

Requiere Windows 10 u 11: . NET Marco 4.8 integrado.

> Windows SmartScreen puede advertir sobre un editor desconocido porque el archivo no está firmado con un certificado pago. Haga clic en "Más información → Ejecutar de todos modos" o constrúyalo usted mismo.

<details>
<summary><b>Cómo verificar que el exe se creó a partir de este código</b></summary>

Cada versión es creada por GitHub Actions desde la fuente y GitHub firma la procedencia de la compilación.:

```bash
gh attestation verify Flipt.exe --repo sailxx/Flipt
```

La suma de comprobación SHA -256 se envía junto al archivo ejecutable en cada versión. (`Flipt.exe.sha256`):

```powershell
Get-FileHash .\Flipt.exe -Algorithm SHA256
```

</details>

## Construir desde la fuente

```bash
git clone https://github.com/sailxx/Flipt.git
```

```bash
Flipt\build.cmd
```

El compilador de C# viene con Windows: no hay nada que instalar.

| Archivo | ¿Qué hay dentro? |
|---|---|
| `Flipt.cs` | Ventana, voltear mosaicos, temporizador, botones. |
| `flipt.ico` | Icono: una cuadrícula de puntos de 3×3 que forma una F |
| `app.manifest` | Se ejecuta sin derechos de administrador |
| `tools/readme/` | Generador de imágenes README (`npm install && node build.mjs`) |

## Política de firma de código

Firma de código gratuita proporcionada por [SignPath.io](https://signpath.io), certificado por [Fundación SignPath](https://signpath.org).

- **que esta firmado:** solo el oficial `Flipt.exe` que GitHub Actions construye desde este repositorio cuando un `v*` etiqueta es empujada (ver `.github/workflows/release.yml`). Las compilaciones de bifurcaciones, sucursales o máquinas locales nunca se firman.
- **Roles de equipo:** Confirmador, revisor y aprobador de cada solicitud de firma. — [@sailxx](https://github.com/sailxx). Se requiere autenticación de dos factores para las cuentas GitHub y SignPath.
- **Privacidad:** este programa no transferirá ninguna información a otros sistemas en red a menos que lo solicite específicamente el usuario o la persona que lo instale u opere.
- **Verificación:** Además de la firma, cada versión lleva un archivo SHA -256 y una certificación de procedencia de compilación GitHub. (`gh attestation verify Flipt.exe --repo sailxx/Flipt`).

## Licencia

[MIT](LICENSE) © sailxx
