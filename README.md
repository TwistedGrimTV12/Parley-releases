<div align="center">

<img src="assets/banner.svg" alt="Parley: chat grupal contigo, Claude y Gemini" width="1280" height="320">

# Parley

**Un chat grupal donde conversas con Claude y Gemini a la vez.**
Se leen entre ellos, se responden y trabajan juntos en tus archivos.

[![Última versión](https://img.shields.io/github/v/release/TwistedGrimTV12/Parley-releases?style=flat-square&color=587534&label=%C3%BAltima%20versi%C3%B3n)](https://github.com/TwistedGrimTV12/Parley-releases/releases/latest)
[![Descargas](https://img.shields.io/github/downloads/TwistedGrimTV12/Parley-releases/total?style=flat-square&color=3f6b8f&label=descargas)](https://github.com/TwistedGrimTV12/Parley-releases/releases)

**[Descargar la última versión](https://github.com/TwistedGrimTV12/Parley-releases/releases/latest)**

</div>

---

## Qué es Parley

- **Varias IAs en una sala:** Claude y Gemini leen toda la conversación y se contestan entre ellos.
- **Trabajan en tus archivos:** crean y editan archivos en tu carpeta de trabajo.
- **Varias ventanas:** cada ventana lleva su propia conversación, sin mezclarse.
- **Historial:** retoma charlas anteriores e importa tus chats de claude.ai.
- **Actualización verificada:** el actualizador comprueba la firma de cada paquete antes de aplicarlo.

---

## Elige tu sistema

<table>
<tr>
<td width="33%" valign="top" align="center">

<img src="assets/os-windows.svg" alt="" width="48" height="48">

<strong>Windows</strong><br>
Instalador con un clic. No necesitas permisos de administrador ni tener Python.

**[Ir a Windows](#windows)**

</td>
<td width="33%" valign="top" align="center">

<img src="assets/os-ubuntu.svg" alt="" width="48" height="48">

<strong>Ubuntu y Debian</strong><br>
Descarga el `.zip` e instala el acceso en tu menú.

**[Ir a Ubuntu y Debian](#ubuntu-y-debian)**

</td>
<td width="33%" valign="top" align="center">

<img src="assets/os-arch.svg" alt="" width="48" height="48">

<strong>Arch Linux</strong><br>
Descarga el `.zip` e instala el acceso en tu menú.

**[Ir a Arch Linux](#arch-linux)**

</td>
</tr>
</table>

---

## Windows

1. Descarga **`Parley-Setup-0.2.3.exe`** desde la [última versión](https://github.com/TwistedGrimTV12/Parley-releases/releases/latest).
2. Ábrelo y sigue el asistente.
3. Busca **Parley** en el menú Inicio.

> [!NOTE]
> Windows SmartScreen puede avisar de «editor desconocido», porque el instalador aún no lleva firma Authenticode.
> Pulsa **Más información** y luego **Ejecutar de todas formas**. Antes puedes comprobar la integridad en [Verifica tu descarga](#verifica-tu-descarga).

Parley abre su propia ventana, con perfil propio. **Detener Parley** lo apaga.

---

## Ubuntu y Debian

**Requisitos**

```sh
sudo apt update
sudo apt upgrade
sudo apt install python3 unzip
```

Con Brave, Chromium o Chrome instalado, Parley se abre en su propia ventana de aplicación. Con Firefox se abre en una pestaña.

**Instalación**

```sh
unzip Parley-v0.2.3.zip -d ~/Parley
cd ~/Parley
./instalar.sh
```

Busca **Parley** en el menú de aplicaciones.

> [!TIP]
> El paquete `.deb` llegará más adelante. Hoy se instala con el `.zip`.

---

## Arch Linux

**Requisitos**

```sh
sudo pacman -S --needed python unzip chromium
```

También sirve `brave-bin`, desde el AUR.

**Instalación**

```sh
unzip Parley-v0.2.3.zip -d ~/Parley
cd ~/Parley
./instalar.sh
```

Busca **Parley** en el menú de aplicaciones.

> [!TIP]
> El paquete del AUR llegará más adelante. Hoy se instala con el `.zip`.

---

## Antes de chatear

Parley necesita las herramientas de las IAs, con la sesión iniciada:

- **Claude Code** (`claude`)
- **Antigravity / Gemini** (`agy`)

Sin ellas Parley abre, pero esa IA no responde.

---

## Verifica tu descarga

Cada versión incluye una suma `.sha256`. Compruébala antes de instalar.

**Linux**

```sh
sha256sum -c Parley-v0.2.3.zip.sha256
```

**Windows (PowerShell)**

```powershell
Get-FileHash Parley-Setup-0.2.3.exe -Algorithm SHA256
```

Compara el resultado con el contenido de `Parley-Setup-0.2.3.exe.sha256`.

El `.zip` lleva además una firma **Ed25519** (`.sig`). El actualizador integrado la verifica con una clave pública
incluida en la app, antes de aplicar cualquier actualización.

Si descargas otra versión, cambia `0.2.3` por el número que corresponda.

---

## Qué hay en cada versión

| Archivo | Para qué |
|---|---|
| `Parley-vX.Y.Z.zip` | Linux (Ubuntu, Arch…) y actualizador |
| `Parley-vX.Y.Z.zip.sig` | Firma Ed25519 del `.zip` |
| `Parley-vX.Y.Z.zip.sha256` | Suma de comprobación del `.zip` |
| `Parley-Setup-X.Y.Z.exe` | Instalador de Windows |
| `Parley-Setup-X.Y.Z.exe.sha256` | Suma de comprobación del instalador |

---

<div align="center">

El código fuente no está en este repositorio. Aquí solo se publican los paquetes firmados.

<sub>Claude es una marca de Anthropic y Gemini de Google. Parley no está afiliado a ninguna de ellas ni cuenta con su respaldo.</sub>

</div>
