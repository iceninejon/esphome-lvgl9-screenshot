# esphome-lvgl-screenshot

An [ESPHome](https://esphome.io/) external component that serves a **JPEG screenshot of the live LVGL screen** over HTTP. Point a browser (or `curl`) at `http://<device>:8080/screenshot` and you get a snapshot of exactly what's on the panel — handy for documenting UIs, debugging layouts, or building dashboards remotely without photographing the screen.

This is an **LVGL 9** port of [dcgrove/esphome-lvgl-screenshot](https://github.com/dcgrove/esphome-lvgl-screenshot) (the original targets the LVGL 8 draw-buffer API). It's been updated for the LVGL 9.x that current ESPHome ships, with a few robustness fixes (see [Notes](#notes)).

## What it does

- Reads the active LVGL draw buffer (`lv_display_get_buf_active()`), converts RGB565 → RGB888, and encodes JPEG (quality 80) using the public-domain [`stb_image_write`](https://github.com/nothings/stb).
- Runs its own tiny `esp_http_server` on a configurable port (default `8080`) — **independent of** ESPHome's `web_server` component.
- Forces a one-shot full re-render at capture time, so your normal UI can stay on efficient **partial** refresh (you do **not** need `full_refresh: true` globally).

## Requirements

| Requirement | Why |
|---|---|
| **ESP-IDF framework** | Uses `esp_http_server` and PSRAM allocation (`USE_ESP_IDF`). Arduino framework is not supported. |
| **PSRAM** | Buffers are large: ~`w*h*3` (RGB888) + ~`w*h*3*0.6` (JPEG). For 480×480 that's ~1.1 MB. |
| **`lvgl: buffer_size: 100%`** | The component captures the full draw buffer; it must hold a complete frame. |
| **16-bit color (`LV_COLOR_DEPTH 16`, RGB565)** | ESPHome's default. Other depths are rejected at compile time. |
| **LVGL 9** | Uses the v9 display/draw-buffer API (current ESPHome). |

## Installation & configuration

```yaml
external_components:
  - source: github://YOUR_GITHUB_USER/esphome-lvgl-screenshot
    components: [lvgl_screenshot]

lvgl:
  buffer_size: 100%        # REQUIRED — full-frame draw buffer
  displays:
    - my_display
  # ... your pages / widgets ...

lvgl_screenshot:
  port: 8080               # optional, default 8080
```

You can also vendor it locally instead of pulling from GitHub:

```yaml
external_components:
  - source:
      type: local
      path: components
    components: [lvgl_screenshot]
```

See [`example.yaml`](example.yaml) for a fuller, runnable skeleton.

## Usage

```bash
# Save a screenshot
curl -s http://my-device.local:8080/screenshot -o shot.jpg

# Or just open it in a browser:
#   http://my-device.local:8080/screenshot
```

## How it works

1. The HTTP handler (running in the `esp_http_server` task) signals the ESPHome main loop via a semaphore and waits (so all LVGL access happens on the main task — thread-safe).
2. On the main loop, the component invalidates the active screen + top layer and calls `lv_refr_now()` — a single synchronous full render into the 100% draw buffer.
3. It converts the RGB565 buffer to RGB888 (undoing `LV_COLOR_16_SWAP` if set) and encodes JPEG into a PSRAM buffer.
4. The handler streams the JPEG back in 4 KB chunks.

## Notes

- **One capture at a time** — concurrent requests get `503`.
- A capture **blocks the main loop briefly** (full render + JPEG encode, ~200–400 ms at 480×480). ESPHome will log a "took a long time" warning during the capture; that's expected and only happens on request.
- **Stride:** the draw-buffer header (`db->header.w/h/stride`) describes only the *last-rendered region*, not the whole buffer, so the component uses the display resolution and `width*2` for stride. (`db->data_size == width*height*2` confirms a full-frame buffer.)
- Tested on ESP32-S3 with an `mipi_rgb` RGB parallel panel (480×480). Should work on other LVGL-9 / ESP-IDF / 16-bit setups with PSRAM.

## Credits & license

- Original component: **[dcgrove/esphome-lvgl-screenshot](https://github.com/dcgrove/esphome-lvgl-screenshot)** — this repo is an LVGL 9 port of that work. Please credit the original author; if you intend to redistribute, check the upstream repository for licensing.
- `stb_image_write.h` by Sean Barrett — public domain / MIT (see header).
