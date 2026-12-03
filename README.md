# Stuffy Meter

> **Just got a Stuffy Meter? Start here to set up your device:**
>
> - **English:** **[Quickstart Guide](https://github.com/chiehmin/stuffy-meter-releases/wiki/Quickstart)** · [Wiki Home](https://github.com/chiehmin/stuffy-meter-releases/wiki)
> - **繁體中文**：**[快速入門指南](https://github.com/chiehmin/stuffy-meter-releases/wiki/快速入門指南)** · [說明首頁](https://github.com/chiehmin/stuffy-meter-releases/wiki/首頁)
> - **Already on Wi-Fi?** Open **[cmwang.dev/stuffy-meter/discovery/](https://cmwang.dev/stuffy-meter/discovery/)** on the same network to find your monitor and open its dashboard automatically.
> - **Flashing or recovering over USB-C?** Open **[cmwang.dev/stuffy-meter/flash/](https://cmwang.dev/stuffy-meter/flash/)** in Chrome or Edge to install the latest factory image in 2 clicks (no Python or drivers needed).
> - **Product Page:** **[cmwang.dev/stuffy-meter](https://cmwang.dev/stuffy-meter)**

Official firmware releases, 3D-printable enclosures, and user guides for the
**Stuffy Meter** — an ESP32-C3 Wi-Fi CO₂ and VOC air-quality monitor available
in two hardware editions (the board revision is printed on the PCB):

- **USB edition** (board rev `3.2`) — USB-C powered
- **Battery edition** (board rev `4.1`) — USB-C + 18650 backup battery

## Guides & Integrations

- **Setup & Quickstart:** [English](https://github.com/chiehmin/stuffy-meter-releases/wiki/Quickstart) · [繁體中文](https://github.com/chiehmin/stuffy-meter-releases/wiki/快速入門指南)
- **Telegram Alerts:** [English](https://github.com/chiehmin/stuffy-meter-releases/wiki/Telegram-Alerts) · [繁體中文](https://github.com/chiehmin/stuffy-meter-releases/wiki/Telegram-推播設定)
- **Prometheus & Grafana (Docker & `/metrics`):** [English](https://github.com/chiehmin/stuffy-meter-releases/wiki/Prometheus-and-Grafana) · [繁體中文](https://github.com/chiehmin/stuffy-meter-releases/wiki/Prometheus-與-Grafana)
- **Smart Home & API:** [Home Assistant (HACS)](https://github.com/chiehmin/ha-stuffy-meter) · [MQTT & Home Assistant](https://github.com/chiehmin/stuffy-meter-releases/wiki/MQTT-and-Home-Assistant) · [REST API](https://github.com/chiehmin/stuffy-meter-releases/wiki/REST-API)

## Firmware & Monitoring Releases

Download the latest release from the [Releases](https://github.com/chiehmin/stuffy-meter-releases/releases/latest) page. Each release contains:

| File | For |
| --- | --- |
| `stuffy_meter_fw<version>_board<rev>.bin` | updating a monitor with board rev `<rev>` (3.2 or 4.1) over Wi-Fi |
| `stuffy_meter_fw<version>_board<rev>_factory.bin` | a new or erased board: the complete image, flashed over USB-C at `0x0` (erases settings) |
| `manifest.json` | automatic updates: the version and image URLs |
| `stuffy_meter_enclosures.zip` | all 3D-printable enclosures organized by folder (`usb/`, `battery/`, `battery-msp1141/`) |
| `stuffy_meter_monitoring_v<version>.tar.gz` | Prometheus + Grafana Docker Compose stack, pre-built dashboards & alert rules |
| `stuffy_meter_icon_512.png`, `stuffy_meter_icon.svg` | Stuffy Meter logo & favicon (512×512 PNG for Telegram Bot `/setuserpic` or app avatars; flat vector SVG) |
| `SHA256SUMS` | checksums: `shasum -a 256 -c SHA256SUMS` |

## 3D-Printable Enclosures

Browse, 3D-preview, or download individual `.stl` files directly by folder under **[`enclosures/`](enclosures/)** (also bundled as `stuffy_meter_enclosures.zip` in every release):

| Folder | Edition / Display | Files |
| --- | --- | --- |
| **[`enclosures/usb/`](enclosures/usb/)** | **USB edition** (board rev `3.2`) | `stuffy_meter_usb_{base,lid,lid_plain}.stl` |
| **[`enclosures/battery/`](enclosures/battery/)** | **Battery edition** (board rev `4.1`, stock upright display board) | `stuffy_meter_battery_{base,lid,lid_plain}.stl` |
| **[`enclosures/battery-msp1141/`](enclosures/battery-msp1141/)** | **Battery edition** (board rev `4.1` + off-the-shelf **MSP1141** 8-pin 1.14" IPS module) | `stuffy_meter_battery_msp1141_{base,lid,lid_plain}.stl` |

- **`*_lid.stl` (labeled):** includes `MODE` and `↻` markings — best for SLA/resin, MJF/SLS, or smooth build plates.
- **`*_lid_plain.stl` (plain):** smooth, unlabeled top surface — recommended for home FDM printers on textured PEI build plates.
- See [`enclosures/README.md`](enclosures/README.md) for print orientation and MSP1141 display-flip setup.

## Updates

From version 1.6.0 on, monitors read
https://github.com/chiehmin/stuffy-meter-releases/releases/latest/download/manifest.json
and install a newer release of the same major version by themselves at night
(02:00 to 05:00 in the monitor's time zone, UTC+8 unless changed; the Battery
edition only on USB power), unless automatic updates are turned off. A new
major version is installed by hand. The Firmware page of a monitor's dashboard
turns automatic updates off, moves the window, or installs a release right
away. A monitor only takes an image built for its circuit, checks its SHA-256,
and goes back to its previous firmware by itself when a new one fails.

A monitor on an older version cannot download from GitHub: upload the `.bin`
of its board once on the dashboard's Firmware page, and it updates itself from
then on.

<details>
<summary><strong>Advanced: flashing a blank or erased board over USB-C</strong></summary>

**Easiest (browser, zero install):** open **[cmwang.dev/stuffy-meter/flash/](https://cmwang.dev/stuffy-meter/flash/)** in Chrome or Edge, select **USB Edition (Board 3.2)** or **Battery Edition (Board 4.1)**, plug in USB-C, and click **Flash Firmware** (also includes a browser serial console, sensor self-test, and Wi-Fi provisioning).

**CLI (`esptool`):**

```sh
python3 -m esptool --chip esp32c3 write_flash 0x0 stuffy_meter_fw<version>_board<rev>_factory.bin
```

Browser flashers (ESP Web Tools, esptool-js) take the `_factory.bin` image at offset `0x0`.
Then join the `StuffyMeter-xxxxxx` Wi-Fi with a phone to set the monitor up
(see the [Quickstart Guide](https://github.com/chiehmin/stuffy-meter-releases/wiki/Quickstart)).

</details>

These releases are built and published automatically from the project's source
repository.
