<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/excalidraw-banner-dark.png">
    <img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/excalidraw-banner.png" alt="excalidraw" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/junkerderprovinz/excalidraw/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/junkerderprovinz/excalidraw/build.yml?branch=main&label=Build&style=for-the-badge&logo=githubactions&logoColor=white" alt="Build" height="36"></a>&nbsp;
  <a href="https://github.com/junkerderprovinz/excalidraw/actions/workflows/lint.yml"><img src="https://img.shields.io/github/actions/workflow/status/junkerderprovinz/excalidraw/lint.yml?branch=main&label=Lint&style=for-the-badge&logo=githubactions&logoColor=white" alt="Lint" height="36"></a>&nbsp;
  <a href="https://hub.docker.com/r/junkerderprovinz/excalidraw"><img src="https://img.shields.io/docker/pulls/junkerderprovinz/excalidraw?style=for-the-badge&logo=docker&logoColor=white&label=Pulls&color=1d99f3" alt="Docker Pulls" height="36"></a>&nbsp;
  <a href="https://github.com/junkerderprovinz/excalidraw/pkgs/container/excalidraw"><img src="https://img.shields.io/badge/Arch-amd64%20%7C%20arm64-success?style=for-the-badge&logo=linux&logoColor=white" alt="Arch" height="36"></a>&nbsp;
  <a href="https://nginx.org"><img src="https://img.shields.io/badge/Server-nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="nginx" height="36"></a>&nbsp;
  <a href="https://go.dev"><img src="https://img.shields.io/badge/Language-Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" height="36"></a>&nbsp;
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-blue?style=for-the-badge&logo=gnu&logoColor=white" alt="License: AGPL-3.0" height="36"></a>
</p>

<br>

<p align="center">
<a href="https://excalidraw.com"><b>Excalidraw</b></a> is a virtual whiteboard for sketches that look
hand-drawn. This is a self-hosted build of it that <b>keeps to itself</b>: shared links, live
collaboration, the session scene, the fonts and the icons all come from your own server, and the
browser never contacts anyone else. One container, one port, nothing to configure.
</p>

<br>

<p><a id="table-of-contents" href="#table-of-contents"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/table-of-contents-dark.svg"><img src=".github/assets/sections/table-of-contents.svg" alt="Table of Contents" width="100%"></picture></a></p>

1. [Download](#1-download)
2. [Support](#2-support)
3. [What it looks like](#3-what-it-looks-like)
4. [What it does](#4-what-it-does)
5. [How it compares](#5-how-it-compares)
6. [Getting started](#6-getting-started)
7. [How AI is used here](#7-how-ai-is-used-here)

<br>

<p><a id="1-download" href="#1-download"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/1-download-dark.svg"><img src=".github/assets/sections/1-download.svg" alt="1. Download" width="100%"></picture></a></p>

<!-- download-buttons: written by scripts/gen_download_buttons.py -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/group-server-dark.svg"><img src=".github/assets/sections/group-server.svg" alt="Server" width="100%"></picture>
</p>
<p align="center">
  <a href="https://ca.unraid.net/apps/excalidraw-12jk2zv0fttlyf"><img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(-23.082,-20.153,888.064,285.606))" alt="Install from Unraid&#x27;s Community Applications" width="168.773" height="54.278"></a>
  <a href="https://mos-official.net/apps.html?search=Excalidraw"><img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(890.918,-20.153,888.064,285.606))" alt="Install from the MOS Hub" width="168.773" height="54.278"></a>
  <a href="https://github.com/junkerderprovinz/zimaos-apps#install"><img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(1804.918,-20.153,888.064,285.606))" alt="Install from the ZimaOS and CasaOS store" width="168.773" height="54.278"></a>
  <a href="https://github.com/junkerderprovinz/umbrel-apps#install"><img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(2718.918,-20.153,888.064,285.606))" alt="Install from the umbrelOS community app store" width="168.773" height="54.278"></a>
  <br>
  <a href="https://github.com/junkerderprovinz/truenas-apps#excalidraw"><img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(3632.918,-20.153,888.064,285.606))" alt="Install on TrueNAS with a ready-made YAML file" width="168.773" height="54.278"></a>
  <a href="#proxmox-ve"><img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(4546.918,-20.153,888.064,285.606))" alt="Run it on Proxmox VE" width="168.773" height="54.278"></a>
  <a href="#synology"><img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(5460.918,-20.153,888.064,285.606))" alt="Run it on a Synology NAS" width="168.773" height="54.278"></a>
  <a href="#qnap"><img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(6374.918,-20.153,888.064,285.606))" alt="Run it on a QNAP NAS" width="168.773" height="54.278"></a>
  <br>
  <a href="#ugreen"><img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(7288.918,-20.153,888.064,285.606))" alt="Run it on a UGREEN NAS" width="168.773" height="54.278"></a>
  <a href="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/compose.yaml"><img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(8202.918,-20.153,888.064,285.606))" alt="Download the docker-compose file" width="168.773" height="54.278"></a>
  <a href="https://github.com/junkerderprovinz/excalidraw/releases/latest"><img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(9116.918,-20.153,888.064,285.606))" alt="Download the source archive" width="168.773" height="54.278"></a>
</p>
<!-- /download-buttons -->

<br>

<p><a id="2-support" href="#2-support"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/2-support-dark.svg"><img src=".github/assets/sections/2-support.svg" alt="2. Support" width="100%"></picture></a></p>

<p align="center">
A one-knight job: I build it, keep it running, work through the issues and add what people ask for, until nothing is missing. It is free, with no accounts, no telemetry, no ads and no paid tier. No asterisk anywhere. Nothing readable ever leaves your own walls. Forged on evenings and weekends, with heart and stubbornness.
</p>

<p align="center">
If it has earned a place on your server or computer, toss a coin to your knight: it helps cover the costs and keeps the project alive. It also makes this knight's heart beat a little faster. Three ways below, whichever suits you.
</p>

<!-- give-buttons: written by scripts/gen_download_buttons.py -->
<p align="center">
  <a href="https://buymeacoffee.com/junkerderprovinz"><img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(10030.918,-20.153,888.064,285.606))" alt="Buy me a coffee" width="168.773" height="54.278"></a>
  <a href="https://www.paypal.com/donate/?hosted_button_id=76FVV52TKXTUS"><img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(10944.918,-20.153,888.064,285.606))" alt="PayPal" width="168.773" height="54.278"></a>
  <a href="https://junkerderprovinz.github.io/junkerderprovinz/"><img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(11858.918,-20.153,888.064,285.606))" alt="Donate with crypto" width="168.773" height="54.278"></a>
</p>
<!-- /give-buttons -->

<br>

<p><a id="3-what-it-looks-like" href="#3-what-it-looks-like"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/3-what-it-looks-like-dark.svg"><img src=".github/assets/sections/3-what-it-looks-like.svg" alt="3. What it looks like" width="100%"></picture></a></p>

The drawing and the names in these pictures are made up.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/screenshots/excalidraw-1.png"><img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/screenshots/excalidraw-1-light.png" alt="An Excalidraw board in dark mode with a plan for a garden shed, and the cursor of a second person called Jonas" width="100%"></picture></p>

### Draw together, on your own server

Send a friend the link and sketch on the same board at the same time. The session runs through the container at your home.

<br>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/screenshots/excalidraw-2.png"><img src="https://raw.githubusercontent.com/junkerderprovinz/excalidraw/main/.github/assets/screenshots/excalidraw-2-light.png" alt="The live collaboration dialog with a session link at nas.local, its QR code and the button to stop the session" width="100%"></picture></p>

### Your link. Your key.

The session link and its QR code point at your server. Everything is encrypted in the browser, so the container only stores what it cannot read.

<br>

<p><a id="4-what-it-does" href="#4-what-it-does"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/4-what-it-does-dark.svg"><img src=".github/assets/sections/4-what-it-does.svg" alt="4. What it does" width="100%"></picture></a></p>

- **The same Excalidraw.** Built from a pinned upstream commit, with one file replaced: the one that talks to Firestore. The encryption and the merge logic for two people drawing at once are unchanged.
- **Shared links and live sessions stay home.** A small Go store over SQLite keeps scenes, rooms and pasted images, and Excalidraw's own room server relays between browsers.
- **Nothing calls out.** The fonts come from the image and the analytics script is gone. A gate at the end of the build fails if any outside address is left in the app.
- **Two features are switches.** The shape library (`ENABLE_LIBRARY`) and text to diagram (`ENABLE_AI`) would contact Excalidraw's servers, so they are off until you turn them on.
- **HTTPS from the first start.** Live collaboration needs a secure context, so the container makes a self-signed certificate and keeps it in `/config`.
- **Nothing to configure.** The app only uses relative paths, so the same image works on a LAN address, behind a reverse proxy and under a subdomain.

<br>

<p><a id="5-how-it-compares" href="#5-how-it-compares"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/5-how-it-compares-dark.svg"><img src=".github/assets/sections/5-how-it-compares.svg" alt="5. How it compares" width="100%"></picture></a></p>

The published Excalidraw image runs the app unchanged, and the app still talks to Excalidraw's own infrastructure. That is how a free hosted service pays for itself, and it is all decided when the app is built, which is why the published image cannot offer it as a setting.

| What | Upstream | Here |
| --- | --- | --- |
| Shared links | `json.excalidraw.com` | this container, in SQLite |
| Live session scene | Google Firestore | this container, in SQLite |
| Pasted images | Firebase Storage | this container, in SQLite |
| Collaboration socket | `oss-collab.excalidraw.com` | this container |
| Fonts | a CDN | this container |
| Analytics | `simpleanalyticscdn.com` | removed |
| Shape library | `libraries.excalidraw.com` | off by default, `ENABLE_LIBRARY` |
| Text to diagram | `oss-ai.excalidraw.com` | off by default, `ENABLE_AI` |

Everything a drawing contains is encrypted in your browser before it is stored. The key sits in the part of the link after the `#`, which browsers never send to a server, so the container holds bytes it cannot read.

<br>

<p><a id="6-getting-started" href="#6-getting-started"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/6-getting-started-dark.svg"><img src=".github/assets/sections/6-getting-started.svg" alt="6. Getting started" width="100%"></picture></a></p>

On Unraid, install **Excalidraw** from [Community Applications](https://ca.unraid.net/apps/excalidraw-12jk2zv0fttlyf). Anywhere else:

```bash
docker run -d --name excalidraw   -p 8443:443   -v /path/to/config:/config   --restart unless-stopped   ghcr.io/junkerderprovinz/excalidraw:latest
```

Then open `https://your-server:8443` and accept the certificate once. Use the HTTPS port: over plain HTTP the browser withholds the cryptography a live session needs, and starting one fails. `/config` holds the database and the certificate, so backing it up backs up everything.

Behind a reverse proxy, point it at port 80 of the container, allow WebSocket upgrades on `/socket.io/` and a body size of 64 MB.

### Other Docker hosts

[compose.yaml](compose.yaml) runs Excalidraw on any Linux server with Docker. Put it in a folder of its own and start it with `docker compose up -d`. The folders are created next to the file.

- **Synology:** see [Synology](#synology) below.
- **QNAP:** see [QNAP](#qnap) below.
- **UGREEN:** see [UGREEN](#ugreen) below.
- **Proxmox:** see [Proxmox VE](#proxmox-ve) below.
- **MOS:** install Excalidraw from the [MOS Hub](https://mos-official.net/apps.html?search=Excalidraw).
- **ZimaOS and CasaOS:** add the [community store](https://github.com/junkerderprovinz/zimaos-apps#install) and install Excalidraw from it.
- **umbrelOS:** add the [community app store](https://github.com/junkerderprovinz/umbrel-apps#install) and install Excalidraw from it.

### Proxmox VE

Excalidraw runs on Proxmox VE 9.2 from its image, tested there. Proxmox 9.1 and newer turn the container image into a container of its own. Without the Docker layer, Excalidraw needs less memory and disk, and Proxmox backs it up together with its container. Its data stays in folders under `/srv/excalidraw` on the host. Proxmox still calls this a technology preview.

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/junkerderprovinz/proxmox-apps/main/image.sh) install excalidraw
```

To update, run the same line with `update` in place of `install`. It replaces the container and keeps the folders and the address.

Docker works just as well, nothing is wrong with it. Create a container with Docker using the Community Scripts and start the compose file in it, as under [Other Docker hosts](#other-docker-hosts):

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/docker.sh)"
```

For a virtual machine instead, take `vm/docker-vm.sh` from the same place.

### Synology

In Container Manager (DSM 7.2 or newer), open **Project** and click **Create**. Pick a folder for Excalidraw and upload [compose.yaml](compose.yaml). Container Manager does not create missing folders, so create the ones the file names under `volumes` in File Station first.

### QNAP

In Container Station, open **Applications** and click **Create**. Paste [compose.yaml](compose.yaml) and point the folders under `volumes` at a share, for example `/share/Container/excalidraw`.

### UGREEN

In the Docker app of UGOS Pro, open **Project** and click **Create**. Pick a folder for Excalidraw and paste [compose.yaml](compose.yaml).

<sub>The Synology logo is a trademark of Synology Inc. and the QNAP logo a trademark of QNAP Systems, Inc., both registered in Taiwan and other regions.</sub>

<br>

<p><a id="7-how-ai-is-used-here" href="#7-how-ai-is-used-here"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/7-how-ai-is-used-here-dark.svg"><img src=".github/assets/sections/7-how-ai-is-used-here.svg" alt="7. How AI is used here" width="100%"></picture></a></p>

One knight builds this, and AI is one of the tools I work with, the same way I work with an editor or a compiler. It helps me write code and documentation and it checks my work, and that saves me a good many evenings. It does not make the decisions, though. I read and understand everything before it ships, and if something here breaks, that is on me and not on the tool.

You do not have to take my word for it. The code is open and every release note is written by hand. The issue tracker shows how problems actually get handled, including the ones I got wrong the first time. If you find something that is not right, open an issue and I will look at it.

<br>

Questions, bugs, ideas and feature requests via [GitHub issues](https://github.com/junkerderprovinz/excalidraw/issues).

<sub>Excalidraw is [MIT-licensed](https://github.com/excalidraw/excalidraw/blob/master/LICENSE) and belongs to the Excalidraw team. This image is not affiliated with or endorsed by Excalidraw.</sub>
