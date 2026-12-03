<p align="center">
  <img src="banner.svg" alt="PhoenixHDX" width="820">
</p>

<p align="center"><img src="media/demo.gif" alt="PhoenixHDX demo: web admin, screens and Windows installer" width="900"></p>

<p align="center">
  <img alt="HDX 7000: supported" src="https://img.shields.io/badge/HDX_7000-supported-2ea44f">
  <img alt="HDX 6000: next" src="https://img.shields.io/badge/HDX_6000-next-f46036">
  <img alt="Linux 6.12" src="https://img.shields.io/badge/Linux-6.12-ffb627">
  <img alt="Web console: es / en / pt-BR" src="https://img.shields.io/badge/web_console-es_%7C_en_%7C_pt--BR-57606a">
</p>

<p align="center"><b>English</b> · <a href="#es">Español</a> · <a href="#pt-br">Português (Brasil)</a></p>

**PhoenixHDX gives a second life to Polycom HDX video-conferencing systems.** It replaces the
original system software with our own: a Linux 6.12 kernel with drivers we wrote for the unit's
processors (three TI DaVinci DM6467, four TI DM642, the TriMedia TM1700 audio DSP), its control
FPGA and the EagleEye III camera. The result is a useful, standards-based device again: an IP
camera, a screen receiver and a meeting room, all configured from a web page served by the unit.

## What a revived HDX does

| | |
|---|---|
| 🎥 **IP camera** | The EagleEye camera as one full-resolution H.264 stream (1080p or 720p) over **RTSP**, **ONVIF** with **PTZ** and **WebRTC**, encoded on the unit's own DSPs. Ready for NVRs, OBS and any ONVIF client. |
| 🖥️ **Screen receiver** | Show a PC, phone or browser on the room displays: **DVI 1** receives **RTMP**, **SRT**, **RTSP** or a browser share (WebRTC); **DVI 2** mirrors it or shows its own stream. |
| 👥 **Meeting room** | A browser-based room (**WebRTC/Janus**) with the HDX camera, table microphones and displays; desktop clients for Windows and macOS. |
| 🌐 **Web console** | Everything is set up from the unit's own web page, in English, Spanish and Portuguese (Brazil). |
| 🛟 **Safe updates** | A/B system slots on the CompactFlash with a trial boot that confirms itself or goes back. |

## Supported models

| Model | Status |
|---|---|
| HDX 7000 | ✅ supported |
| HDX 6000 | 🔜 next |
| Other HDX models | detected and refused by the installer (nothing is written) |

## Repositories

| Repository | What | Visibility |
|---|---|---|
| [`develop`](https://github.com/phoenixhdx/develop) | Where the firmware is built: system software, web console, DSP firmware, image and installer | private |
| [`firmware`](https://github.com/phoenixhdx/firmware) | Published releases: one branch per model, images in GitHub Releases | private |
| [`presencia`](https://github.com/phoenixhdx/presencia) | **HDX Presencia**: Windows and macOS client to join the room and calls | private |
| [`audio`](https://github.com/phoenixhdx/audio) | **HDX Audio**: the HDX microphones and speakers as Windows sound devices | private |
| [`linux`](https://github.com/phoenixhdx/linux) | The kernel: Linux 6.12 stable + HDX drivers (branch `phoenixhdx-6.12`) | public |
| [`qemu`](https://github.com/phoenixhdx/qemu) | QEMU with an emulated HDX 7000 board (branch `phoenixhdx-11.1`) | public |
| [`obs-network-device`](https://github.com/phoenixhdx/obs-network-device) | Fork of an OBS Studio plugin for ONVIF network cameras, PTZ included | public |

## Getting it

Releases are not public yet. Each release will ship a system image plus
**`phoenixhdx-installer.exe`**, a single self-contained Windows program for technicians (English,
Spanish and Portuguese): enter the unit's IP and admin password, **Detect**, **Install**. It uses
only the access the owner already has — no exploit, no bypass — keeps a full copy of what it
replaces and verifies every byte it writes.

## Screenshots

<table>
<tr><td width="50%" align="center"><img src="media/02-inicio-es.png" alt="Home: modes and services"><br><sub>Home: modes and services</sub></td><td width="50%" align="center"><img src="media/03-sala-es.png" alt="Meeting room"><br><sub>Meeting room</sub></td></tr>
<tr><td width="50%" align="center"><img src="media/04-camara-video-es.png" alt="Camera: video and PTZ (click to center, drag to zoom)"><br><sub>Camera: video and PTZ (click to center, drag to zoom)</sub></td><td width="50%" align="center"><img src="media/08-pantallas-entradas-es.png" alt="Screens: inputs, outputs and EDID"><br><sub>Screens: inputs, outputs and EDID</sub></td></tr>
<tr><td width="50%" align="center"><img src="media/16-equipo-claves-es.png" alt="Every key and access in one place"><br><sub>Every key and access in one place</sub></td><td width="50%" align="center"><img src="media/20-sistema-estado-es.png" alt="System status and services"><br><sub>System status and services</sub></td></tr>
<tr><td width="50%" align="center"><img src="media/24-inicio-en.png" alt="The web in English (also Spanish and Portuguese)"><br><sub>The web in English (also Spanish and Portuguese)</sub></td><td width="50%" align="center"><img src="media/34-instalador-detectado.png" alt="Windows installer: a Polycom HDX 7000 detected"><br><sub>Windows installer: a Polycom HDX 7000 detected</sub></td></tr>
</table>

<sub>Captured on the emulated unit (QEMU); live camera video needs the real hardware. Serial numbers, MACs and keys are blurred.</sub>

## Disclaimer

PhoenixHDX is an independent project. It is **not affiliated with, endorsed by or sponsored by
Polycom, Inc. or HP Inc.** "Polycom", "HDX" and "EagleEye" are trademarks of their respective
owners and are used here only to identify the hardware the project runs on.

---

<a name="es"></a>
<details>
<summary><b>Español</b></summary>

**PhoenixHDX les da una segunda vida a los equipos de videoconferencia Polycom HDX.** Reemplaza el
software original por uno propio: un kernel Linux 6.12 con drivers nuestros para los procesadores
del equipo (tres TI DaVinci DM6467, cuatro TI DM642, el DSP de audio TriMedia TM1700), su FPGA de
control y la cámara EagleEye III. El resultado vuelve a ser un equipo útil y estándar: cámara IP,
receptor de pantalla y sala de reuniones, todo configurado desde una página web que sirve el equipo.

### Qué hace un HDX revivido

| | |
|---|---|
| 🎥 **Cámara IP** | La cámara EagleEye como un flujo H.264 a máxima definición (1080p o 720p) por **RTSP**, **ONVIF** con **PTZ** y **WebRTC**, codificado en los DSP del propio equipo. Listo para grabadores (NVR), OBS y cualquier cliente ONVIF. |
| 🖥️ **Receptor de pantalla** | Mostrar una PC, un teléfono o un navegador en las pantallas de la sala: el **DVI 1** recibe **RTMP**, **SRT**, **RTSP** o lo compartido desde un navegador (WebRTC); el **DVI 2** lo espeja o muestra su propio flujo. |
| 👥 **Sala de reuniones** | Una sala en el navegador (**WebRTC/Janus**) con la cámara, los micrófonos de mesa y las pantallas del HDX; clientes para Windows y macOS. |
| 🌐 **Consola web** | Todo se configura desde la página web del equipo, en español, inglés y portugués (Brasil). |
| 🛟 **Actualizaciones seguras** | Sistema en dos slots (A/B) en la CompactFlash, con arranque a prueba que se confirma solo o vuelve atrás. |

### Modelos

| Modelo | Estado |
|---|---|
| HDX 7000 | ✅ soportado |
| HDX 6000 | 🔜 el próximo |
| Otros HDX | el instalador los detecta y los rechaza (no escribe nada) |

### Repositorios

| Repositorio | Qué es | Visibilidad |
|---|---|---|
| [`develop`](https://github.com/phoenixhdx/develop) | Donde se arma el firmware: sistema, consola web, firmware de los DSP, imagen e instalador | privado |
| [`firmware`](https://github.com/phoenixhdx/firmware) | Versiones publicadas: una rama por modelo, imágenes en GitHub Releases | privado |
| [`presencia`](https://github.com/phoenixhdx/presencia) | **HDX Presencia**: cliente para Windows y macOS para entrar a la sala y a las llamadas | privado |
| [`audio`](https://github.com/phoenixhdx/audio) | **HDX Audio**: los micrófonos y parlantes del HDX como dispositivos de sonido de Windows | privado |
| [`linux`](https://github.com/phoenixhdx/linux) | El kernel: Linux 6.12 estable + drivers del HDX (rama `phoenixhdx-6.12`) | público |
| [`qemu`](https://github.com/phoenixhdx/qemu) | QEMU con la placa del HDX 7000 emulada (rama `phoenixhdx-11.1`) | público |
| [`obs-network-device`](https://github.com/phoenixhdx/obs-network-device) | Fork de un plugin de OBS Studio para cámaras de red ONVIF, con PTZ | público |

### Cómo conseguirlo

Todavía no hay versiones públicas. Cada versión va a traer la imagen del sistema y
**`phoenixhdx-installer.exe`**, un único programa para Windows pensado para técnicos (en español,
inglés y portugués): la IP del equipo y la contraseña de administrador, **Detectar**, **Instalar**.
Usa sólo el acceso que el dueño ya tiene —sin exploits ni atajos—, guarda una copia completa de lo
que reemplaza y verifica cada byte que escribe.

### Aviso

PhoenixHDX es un proyecto independiente, **sin relación con Polycom, Inc. ni con HP Inc.**, que no
lo respaldan ni lo patrocinan. "Polycom", "HDX" y "EagleEye" son marcas de sus respectivos dueños y
se usan sólo para identificar el hardware en el que corre el proyecto.

</details>

<a name="pt-br"></a>
<details>
<summary><b>Português (Brasil)</b></summary>

**O PhoenixHDX dá uma segunda vida aos sistemas de videoconferência Polycom HDX.** Ele substitui o
software original por um nosso: um kernel Linux 6.12 com drivers que escrevemos para os
processadores do equipamento (três TI DaVinci DM6467, quatro TI DM642, o DSP de áudio TriMedia
TM1700), a FPGA de controle e a câmera EagleEye III. O resultado volta a ser um equipamento útil e
baseado em padrões: câmera IP, receptor de tela e sala de reunião, tudo configurado por uma página
web servida pelo próprio equipamento.

### O que um HDX revivido faz

| | |
|---|---|
| 🎥 **Câmera IP** | A câmera EagleEye como um fluxo H.264 em resolução máxima (1080p ou 720p) por **RTSP**, **ONVIF** com **PTZ** e **WebRTC**, codificado nos DSPs do próprio equipamento. Pronto para NVRs, OBS e qualquer cliente ONVIF. |
| 🖥️ **Receptor de tela** | Mostrar um PC, um celular ou um navegador nas telas da sala: a **DVI 1** recebe **RTMP**, **SRT**, **RTSP** ou o compartilhamento de um navegador (WebRTC); a **DVI 2** espelha ou mostra o seu próprio fluxo. |
| 👥 **Sala de reunião** | Uma sala no navegador (**WebRTC/Janus**) com a câmera, os microfones de mesa e as telas do HDX; clientes para Windows e macOS. |
| 🌐 **Console web** | Tudo é configurado pela página web do equipamento, em português (Brasil), inglês e espanhol. |
| 🛟 **Atualizações seguras** | Sistema em dois slots (A/B) no CompactFlash, com inicialização de teste que se confirma sozinha ou volta atrás. |

### Modelos

| Modelo | Status |
|---|---|
| HDX 7000 | ✅ suportado |
| HDX 6000 | 🔜 o próximo |
| Outros HDX | o instalador detecta e recusa (nada é gravado) |

### Repositórios

| Repositório | O que é | Visibilidade |
|---|---|---|
| [`develop`](https://github.com/phoenixhdx/develop) | Onde o firmware é construído: sistema, console web, firmware dos DSPs, imagem e instalador | privado |
| [`firmware`](https://github.com/phoenixhdx/firmware) | Versões publicadas: um branch por modelo, imagens no GitHub Releases | privado |
| [`presencia`](https://github.com/phoenixhdx/presencia) | **HDX Presencia**: cliente para Windows e macOS para entrar na sala e nas chamadas | privado |
| [`audio`](https://github.com/phoenixhdx/audio) | **HDX Audio**: os microfones e alto-falantes do HDX como dispositivos de som do Windows | privado |
| [`linux`](https://github.com/phoenixhdx/linux) | O kernel: Linux 6.12 estável + drivers do HDX (branch `phoenixhdx-6.12`) | público |
| [`qemu`](https://github.com/phoenixhdx/qemu) | QEMU com a placa do HDX 7000 emulada (branch `phoenixhdx-11.1`) | público |
| [`obs-network-device`](https://github.com/phoenixhdx/obs-network-device) | Fork de um plugin do OBS Studio para câmeras de rede ONVIF, com PTZ | público |

### Como obter

Ainda não há versões públicas. Cada versão vai trazer a imagem do sistema e o
**`phoenixhdx-installer.exe`**, um único programa para Windows pensado para técnicos (em português,
inglês e espanhol): o IP do equipamento e a senha de administrador, **Detectar**, **Instalar**. Ele
usa só o acesso que o dono já tem — sem exploits nem atalhos —, guarda uma cópia completa do que
substitui e verifica cada byte que grava.

### Aviso

O PhoenixHDX é um projeto independente, **sem relação com a Polycom, Inc. nem com a HP Inc.**, que
não o endossam nem o patrocinam. "Polycom", "HDX" e "EagleEye" são marcas de seus respectivos donos
e são usadas apenas para identificar o hardware em que o projeto roda.

</details>
