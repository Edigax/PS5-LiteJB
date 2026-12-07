<p align="center">
  <img src="./assets/icon.svg" width="128" alt="PS5 LiteJB" />
</p>

<h1 align="center">PS5-LiteJB</h1>

<p align="center">
  <b>by Edigax</b><br>
  Minimal, fast, zero-bloat offline PS5 WebKit jailbreak tile powered by the latest <b>Wobkot</b> engine.<br>
  Supports PS5 firmwares <b>3.00–13.60</b>.
</p>

---

## Why PS5-LiteJB?

Most WebKit setups rely on external DNS servers that can go down, or bundle heavy extra tools you don't always want running on every boot. **PS5-LiteJB** is focused purely on being a clean, rock-solid baseline:

- **Offline PS5 Homescreen Tile (`LITE00001`):** Installs a dedicated PS5 Electric Blue tile that runs offline straight from AppCache (port `18182`, coexists safely beside other loaders).
- **Latest Wobkot Engine (`Relapse` + `Poops`):** Updated with Wobkot's **offline Relapse fix** (`RTA_DST | RTA_GATEWAY | RTA_AUTHOR`) so Relapse works cleanly even without an active network connection, with automatic `Poops` fallback on offline `7.00–12.00`.
- **Up-to-Date Payload Loader:** Embeds `elfldr` and `ps5-unified-autoloader` built with the latest **Payload Manager** (`v0.6.6` in `v1.0`), or runs your minimal `/data/ps5_autoloader/autoload.txt` / USB chain cleanly.
- **Minimal Overhead:** Clean separated HTML/CSS/JS frontend engineered to leave maximum WebKit heap headroom before Wobkot fires.

---

## Installation

### Option 1: Already Jailbroken (Recommended)
1. Download **`PS5_LiteJB_v1.0.elf`** from [Releases](https://github.com/Edigax/PS5-LiteJB/releases).
2. Send it to your PS5 using `elfldr` (`port 9021`) or Payload Manager.
3. Wait for the PS5 browser to cache 100% and show **`Installed successfully`**.
4. **Reboot once**, then launch **PS5 LiteJB** directly from your PS5 homescreen.

### Option 2: Not Jailbroken Yet (Initial Setup Host)
1. Download **`ps5-litejb-host_v1.0.py`** from [Releases](https://github.com/Edigax/PS5-LiteJB/releases) and run it with Python 3 on your Mac/PC.
2. Set your PS5 network DNS to your Mac/PC IP address.
3. Open **Settings → User's Guide** on your PS5 to cache the offline installer and install the tile.
4. Restore normal/offline network settings, **reboot once**, and launch **PS5 LiteJB** from your homescreen.

---

## Automated Payloads (`autoload.txt`)

- **With `autoload.txt`:** Place your bare-minimum payloads (e.g., `kstuff-ng`, `ShadowMount+`) and an `autoload.txt` in `/data/ps5_autoloader/` or the root of a USB drive (`/mnt/usb0/ps5_autoloader/`).
- **Without `autoload.txt`:** Automatically launches **Payload Manager (`v0.6.6`)** so you can manage payloads directly.

---

## Project Layout

```text
PS5-LiteJB/
├── VERSION                 # Official release version ("1.0")
├── Makefile                # Modular page, AppCache registry, ELF & host targets
├── build_release.sh        # Builds ELF + host + SHA256SUMS
├── include/                # litejb.h, installer_config.h
├── src/                    # Native PS5 installer ELF (main.c, http_server.c)
├── frontend/
│   ├── installer/          # Split index.html, style.css, installer.js
│   ├── launcher/           # Electric Blue WebKit UI (index.html, style.css, app.js)
│   └── pointer/            # Homescreen entry gate (index.html, boot.js)
├── payloads/               # Exploit orchestrator (autoloader.js) & handoff (autoload.js)
├── assets/                 # Custom SVG emblem, icon0.png (512x512), icon.ico, param.json.template
└── tools/                  # Build, deps, icon, registry & verification scripts
```

---

## Building from Source

Requires `ps5-payload-sdk` (`PS5_PAYLOAD_SDK` set, e.g. `source ps5-env/env.sh`), `libmicrohttpd` static target build, Python 3, Make, and `xxd`:

```bash
./tools/download_deps.sh
./build_release.sh
python3 tools/test_modular_build.py
```

---

## Credits

- **Edigax** — **PS5 LiteJB** creator (Electric Blue UI/icon, modular structure, curated release)
- **[ufm42](https://github.com/ufm42)** — [Wobkot](https://github.com/ufm42/wobkot) (userland, ROP & offline Relapse implementation)
- **[itsPLK](https://github.com/itsPLK)** — [ps5-webkit-autoloader](https://github.com/itsPLK/ps5-webkit-autoloader), [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader), [ps5-unified-autoloader](https://github.com/itsPLK/ps5-unified-autoloader), [ps5-payload-manager](https://github.com/itsPLK/ps5-payload-manager) & [ps5-elfldr](https://github.com/itsPLK/ps5-elfldr)
- **[john-tornblom](https://github.com/john-tornblom)** — [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk) & [elfldr](https://github.com/ps5-payload-dev/elfldr)
- **[jordyidk](https://github.com/jordyidk)** & contributors — [slopkit (Poops)](https://github.com/jordyidk/slopkit)
- **[soniciso1](https://github.com/soniciso1)** & **[ntfargo](https://github.com/ntfargo)** — [Relapse](https://github.com/soniciso1/relapse) & CSSFontFace exploit research

---

## License

Licensed under **GNU General Public License v3.0** — see [LICENSE](./LICENSE).
