# esp32c3-pm25-monitor

Firmware for the Dustboy Kit ESP32-C3 PM2.5 monitor — the boards this wiki calls
`DBK-001`, `DBK-002`, `DBK-010`, publishing readings over MQTT (`dbk/<board>/pm2_5`).

## Flash the firmware

**[DustBoy Web Installer](https://wplus-ota.pages.dev/)** — flash this firmware straight
from the browser via [ESP Web Tools](https://esphome.github.io/esp-web-tools/), no
toolchain install needed. Lists the DustBoy firmware variants and walks through USB
serial drivers if your OS needs one.

![DustBoy Web Installer](images/00-dustboy-installer.jpg)

## Dashboards

A companion project turned the boards' MQTT stream into 22 browser-based "wall"
displays — big-screen, non-technical views answering one question: **should we go
outside?**

**Try them live:** https://laris-co.github.io/hermes-haos-addons/

No login, no setup — every page connects on its own. See
[Dashboard Gallery](Dashboard-Gallery) (Thai) or
[Dashboard Gallery (EN)](Dashboard-Gallery-EN) for screenshots and what each one does.

## Board identity

Every board's MQTT discovery `name` is identically `"PM2.5"` — the dashboards (and
anything else consuming this feed) must read the board id out of the **`state_topic`**
(e.g. `dbk/DBK-002/pm2_5`), never the discovery name.

## Bilingual

Every dashboard supports `?lang=th` / `?lang=en` (falls back to the browser's own
language, then English).

## US EPA PM2.5 scale

The scale every dashboard bands against, µg/m³:

| Band | Range |
|---|---|
| Good | 0 – 12.0 |
| Moderate | 12.1 – 35.4 |
| Unhealthy for Sensitive Groups | 35.5 – 55.4 |
| Unhealthy | 55.5 – 150.4 |
| Very Unhealthy | 150.5 – 250.4 |
| Hazardous | 250.5 and above |
