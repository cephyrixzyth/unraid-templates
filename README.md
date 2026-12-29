# Oneirodex for Unraid Community Applications

This repository contains the Unraid Community Applications profile and the Docker template for [Oneirodex](https://github.com/cephyrixzyth/Oneirodex), a self-hosted household game library.

## Install

Install **Oneirodex** from the Unraid Apps tab. The template runs a single container with PostgreSQL embedded; no separate database container is needed.

- Keep **Appdata** on cache or SSD storage. It contains the database, generated secrets, logs, and user data. Back it up with the container stopped.
- Map **Games** to the share to scan. The template mounts this path read-only at `/storage`.
- Open the WebUI after installation and complete the first-run setup wizard.

The image is published at [Docker Hub](https://hub.docker.com/r/cephyrixzyth/oneirodex) for `linux/amd64` and `linux/arm64`.

## Links

- Project and source: [cephyrixzyth/Oneirodex](https://github.com/cephyrixzyth/Oneirodex)
- Unraid setup guide: [Community Apps and Docker Hub](https://github.com/cephyrixzyth/Oneirodex/blob/main/docs/runbooks/unraid-community-apps.md)
- Issues: [Oneirodex issue tracker](https://github.com/cephyrixzyth/Oneirodex/issues)

Oneirodex is intended for software you are authorized to share. The image does not include BIOS or firmware.

## Audiotheca

[Audiotheca](https://github.com/cephyrixzyth/Audiotheca) scans, deduplicates and organizes large audio-software and sample libraries, and includes Studio, a browser DAW with DJ decks and 3D listening rooms. The template is in [`audiotheca/audiotheca.xml`](audiotheca/audiotheca.xml) and installs `ghcr.io/cephyrixzyth/audiotheca` (web UI and API engine in one container).

- Map **Library** to the share to scan. It is mounted read-only at `/library` by default.
- Set **API token** and **Proxy secret** to two different long random strings (`openssl rand -hex 32`).
- Put your server IP or hostname in **TLS hostnames**, then open the WebUI over HTTPS on port 4211 and accept the self-signed certificate once (plain HTTP on 4210 redirects there). Studio recording, MIDI, VR and the DJ key lock need HTTPS.

Issues: [Audiotheca issue tracker](https://github.com/cephyrixzyth/Audiotheca/issues). The AGPL-3.0 license in this repository covers the template files; the Audiotheca application is licensed separately.

## Biblionox

[Biblionox](https://github.com/cephyrixzyth/Biblionox) is a self-hosted library for ebooks, audiobooks, comics, manga, podcasts, magazines and physical books. The template is in [`biblionox/biblionox.xml`](biblionox/biblionox.xml) and installs [`cephyrixzyth/biblionox`](https://hub.docker.com/r/cephyrixzyth/biblionox) for `linux/amd64` and `linux/arm64`.

- Keep **App data** on cache or SSD storage and back it up. It holds the database, settings and covers.
- Map your **Books**, **Audiobooks** and **Comics** shares, then add each one as a library under **Admin**.
- Set **Secrets key** to a long random string (`openssl rand -hex 32`) and keep a copy.

Issues: [Biblionox issue tracker](https://github.com/cephyrixzyth/Biblionox/issues)

## Noctiflux

[Noctiflux](https://github.com/cephyrixzyth/Noctiflux) watches folders and runs each new file through a blueprint, a set of steps you connect in the browser. The template is in [`noctiflux/noctiflux.xml`](noctiflux/noctiflux.xml) and installs `ghcr.io/cephyrixzyth/noctiflux` for `linux/amd64` and `linux/arm64`.

- Set **Desk address** to the exact address you will open, for example `http://192.168.1.10:8787`. Any other address gets a 403 page.
- Map **Media** to the share to process. Inside Noctiflux it is `/media`, so a library for its movies folder is `/media/movies`.
- Keep **Appdata** on cache or SSD storage with room for your largest files. It holds the database and working copies.
- On the first start, open the WebUI and enter the claim key from the container log to create the administrator, or set **Administrator username** and **Administrator password** in the template before installing. To rename an account later, use **Sign-in settings → Local accounts → Edit** in the WebUI.
- If you add another path to the container, add it to **Path map** (advanced settings) as well, or blueprint steps cannot write there.
- For the **Torrents** page (1.3.0 and later), choose **Add another Path, Port, Variable, Label or Device** and add container port `6881` twice, once as TCP and once as UDP, each with host port `6881`. Without it downloads work, but slower. If another torrent client already uses 6881, take another number for both ports and enter it under **Torrent settings** as well.
- To convert films on the **Player** page (1.3.0 and later) with an Intel or AMD graphics card, add the device `/dev/dri` in the same way, then choose the card under **Player → Setup**. This has not been tested on an Unraid server.

Issues: [Noctiflux issue tracker](https://github.com/cephyrixzyth/Noctiflux/issues). The AGPL-3.0 license in this repository covers the template files, not the Noctiflux application.
