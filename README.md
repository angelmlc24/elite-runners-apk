# Elite Runners — descargas de la app Android

Repositorio **oficial de descargas** de la aplicación Android de **Elite Runners**, la tienda en línea de zapatillas
de running desarrollada como proyecto de tesis.

Este repositorio **solo distribuye el instalador (APK)**. No contiene código fuente, configuración del proyecto,
datos ni secretos: el código de la aplicación y de la tienda web se mantiene en repositorios aparte.

## Descargas

Las versiones se publican en la sección **[Releases](https://github.com/angelmlc24/elite-runners-apk/releases)**.
Cada versión incluye:

- el archivo `.apk` para instalar,
- el número de versión y la fecha,
- la huella SHA-256 del archivo, para comprobar que la descarga está íntegra.

> Versión actual: **[1.0.0](https://github.com/angelmlc24/elite-runners-apk/releases/tag/v1.0.0)** (30/11/2026).

## Instalación en Android

1. Abre la versión más reciente en **Releases** y descarga el archivo `.apk`.
2. Si Android lo pide, permite instalar aplicaciones de este origen (*Instalar apps desconocidas*).
3. Abre el archivo descargado y confirma la instalación.

## Comprobar la descarga (opcional)

Compara la huella del archivo con la SHA-256 indicada en la versión:

- Windows (PowerShell): `Get-FileHash .\archivo.apk -Algorithm SHA256`
- macOS / Linux: `shasum -a 256 archivo.apk`
