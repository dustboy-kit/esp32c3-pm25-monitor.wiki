# Firmware Gallery

**[DustBoy Web Installer](https://wplus-ota.pages.dev/)** — flash DustBoy firmware straight
from the browser via [ESP Web Tools](https://esphome.github.io/esp-web-tools/): pick a
variant, plug in the board over USB, click install. No toolchain, no `esphome` CLI, no
account.

![DustBoy Web Installer](images/00-dustboy-installer.jpg)

## What's on it

- **41 firmware variants** (`Wplus000`–`Wplus035`, `Wplus100`–`Wplus104`) — each one a
  distinct hardware/firmware build, listed by name with its build hash so you can confirm
  you're flashing the exact bits you expect.
- **Desktop Chrome or Edge only** — ESP Web Tools needs Web Serial, which those two ship
  and Android/iOS/Firefox/Safari currently don't.
- **USB driver links** built in (CH340/CH341, the common ESP32 USB-serial chips), for
  Windows and Mac, in case the board doesn't show up as a serial port at all.

## Where this lives

The installer itself is a separate small project
(`esphome-fw/cfworkers/fw-web-installer`, deployed to Cloudflare Pages as
`wplus-ota.pages.dev`) — not part of this firmware repo directly, but it's what actually
puts `esp32c3-pm25-monitor`'s builds onto real hardware, so it's documented here.

See also: [Dashboard Gallery](Dashboard-Gallery) (Thai) /
[Dashboard Gallery (EN)](Dashboard-Gallery-EN) for what the data looks like once a board
is flashed and reporting.
