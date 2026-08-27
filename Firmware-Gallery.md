# Firmware Gallery — the 30-screen 128×32 OLED simulator

This repo's `dbk.yaml`/`factory.yaml` share one `display:` lambda across every board.
`sim/gallery.yaml` is a single firmware that cycles through **30 distinct screen
designs** on a 128×32 SSD1306 OLED (i2c, addr `0x3C`) — one compile proves every
lambda, one flash puts the whole gallery on real glass.

## The point: no reimplementation, no drift

A hand-drawn JS mock of an OLED display looks right until the real lambda changes and
nobody remembers to update the mock — then it's silently wrong. This gallery avoids that
by construction: `tools/lab-sim.py` lifts a device's `display:` lambda **out of the real
config, unchanged**, and drops it into an ESPHome `platform: host` + SDL build. The exact
same C++ characters compile into both the simulator binary and the firmware `.bin` — if
the simulator renders wrong, the firmware is wrong the same way, because there is only
one source of truth to get wrong.

```bash
just lab-sim dbk         # compiles + runs the real lambda in ESPHome's native SDL window
just lab-sim-build dbk   # build-only check (verifies an actual rebuild happened, not a stale binary)
```

What the `host` platform can't do (measured against ESPHome 2026.8.1, so the sim config
stubs these out rather than pretending they work): `wifi` validates but fails to compile
(`wifi_component.cpp` needs `lwip/dns.h`, unavailable off-target); `mqtt` is rejected at
validation, `host` isn't in its platform list; `uart` compiles but rejects `rx_pin`/
`tx_pin` — it wants a real serial `port:` instead.

## Safe to look at, safe to share

`sim/gallery.yaml` carries **zero credentials by design** — no `wifi:`, no `api:`, no
`ota:` block, nothing copied from the real per-board configs except hardware pin blocks.
Every one of the 30 lambdas is audited for the no-sensor case too: a bare
ESP32-C3 + OLED with no PMS7003 attached renders all 30 screens with zeros, not the
hollow boxes a `NaN` would otherwise draw.

## Browser previews (companions, not the source of truth)

Two JS ports exist for glancing at all 30 designs without running the native simulator —
`tools/screen-gallery.html` and the HA add-on's `preview.html`. Both are **hand-ports**:
real baked glyph bitmaps, but the drawing logic is manually kept in sync with the lambda,
not read from it at runtime. If the lambda changes, these need a manual re-sync or they
silently disagree with the real firmware — the native `lab-sim` above is what actually
proves correctness.

## Live in-browser editor: ESPHome 128×32 Canvas Simulator

**[dbk-oled-studio.pages.dev](https://dbk-oled-studio.pages.dev/tools/esphome-canvas-simulator)**
goes a step further than the two ports above: paste (or edit) a real
`display: lambda:` block, hit **Compile & render**, and it translates the actual ESPHome
YAML lambda to JavaScript on the fly and draws it on a scalable 128×32 canvas — no
ESPHome install, no compile toolchain, entirely in the browser. All 30 gallery designs
are pre-loaded as clickable thumbnails; PM1/PM2.5/PM10, Wi-Fi and MQTT state are live
inputs so you can see how a design responds to different readings without touching real
sensors.

![ESPHome 128×32 Canvas Simulator](images/03-dbk-oled-studio.jpg)

Built in a separate session (Codex, not this repo's usual Claude-Code tooling) and
deployed independently to Cloudflare Pages — noted here for transparency. It's read-only
against this repo (nothing here writes back to `sim/gallery.yaml`), carries no
credentials, and is safe to link.

## Flashing real hardware

For actually putting firmware on a board (not previewing it), see the
**[DustBoy Web Installer](https://wplus-ota.pages.dev/)** — a separate project
(`esphome-fw/cfworkers/fw-web-installer`) that flashes real DustBoy hardware builds
straight from the browser via ESP Web Tools, no toolchain needed.

See also: [Dashboard Gallery](Dashboard-Gallery) (Thai) /
[Dashboard Gallery (EN)](Dashboard-Gallery-EN) for what the data looks like once a board
is flashed and reporting.
