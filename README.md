# esphome-storage-interface

## Purpose
One storage interface for ESPHome: SD cards, USB drives, network shares, flash chips and more register with one
registry, are reached by one path scheme (`/sdcard/...`, `/usb/...`, `/nfs/...`) and share one asynchronous worker
for copies, moves, listings and file streams. On top: file actions, exFAT, ISO images, a web file API and browser.

## How it works
`storage:` is the registry; it mounts nothing itself. Drivers (esphome-storage-drivers, esphome-usb-drivers) register
their storages under a mount path. One worker task, started only when a driver needs it, runs the jobs and streams
with a shared PSRAM transfer buffer; `storage.*` actions and conditions work on full paths. On `web_server` (version 3,
ESP-IDF), `web_file_api` adds the HTTP file API, `web_file_browser` a file browser as a tab of the page and
`webdav_server` WebDAV; the raw API is part of `web_server`. ESPHome's own `filesystem`, `littlefs`, `fatfs`,
`internal_flash`, `nor_flash`, `ram_disk` and `sd_spi` are not part of `p1ngb4ck/esphome` `dev`: `storage` and the
storage drivers stand in their place.

## Quick start
Chips: ESP32, ESP32-S2, ESP32-S3, ESP32-P4

Needs: [esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform); the web server also
[esphome-network](https://github.com/p1ngb4ck/esphome-network) and
[esphome-cert-store](https://github.com/p1ngb4ck/esphome-cert-store)

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-storage-interface@main
    components: [storage, web_server, web_server_base, web_server_idf, web_file_api, web_file_browser]
  - {source: github://p1ngb4ck/esphome-esp32-platform@main, components: [esp32, psram]}
  - {source: github://p1ngb4ck/esphome-network@main, components: [network, ethernet, mdns]}
  - {source: github://p1ngb4ck/esphome-cert-store@main, components: [cert_store]}

ethernet: {type: W5500, clk_pin: GPIO18, mosi_pin: GPIO21, miso_pin: GPIO14, cs_pin: GPIO13, interrupt_pin: GPIO4}
psram:
storage:
web_server: {version: 3}
web_file_api: {max_dir_entries: 64}
web_file_browser: {variant: advanced}
button:
  - platform: template
    name: Write log line
    on_press:
      - storage.file_append: {path: /sdcard/log.txt, content: "pressed"}
```

Use your board's pins (or your Wi-Fi). A driver registers a storage, e.g. `sd_storage` of
[esphome-storage-drivers](https://github.com/p1ngb4ck/esphome-storage-drivers) at `/sdcard`.

## Main options
| Option | What it does | Default |
|---|---|---|
| [`psram_transfer_buffer_size`](CONFIGURATION.md#storage) | shared PSRAM buffer for copies, streams | 25 % of PSRAM |
| [`max_pending` / `max_streams`](CONFIGURATION.md#storage) | jobs queued / file streams open at once | `4` / `2` |
| [`on_registered`](CONFIGURATION.md#storage) | automation when a storage registers | - |
| [`iso_mount`](CONFIGURATION.md#iso-images) | ISO images as read-only storages | - |
| [`storage.*` actions](CONFIGURATION.md#actions-and-conditions) | write, read, copy, move, list, mount, raw | - |
| [`web_file_api`](CONFIGURATION.md#web_file_api) | HTTP file endpoints under `/files/` | off |
| [`web_file_browser: variant`](CONFIGURATION.md#web_file_browser) | file manager, `simple` or `advanced` | `simple` |
| [`webdav_server: root`](CONFIGURATION.md#webdav_server) | the folder WebDAV serves | `/` |
| [`web_server: tls_certificate`](CONFIGURATION.md#https) | HTTPS with a certificate of `cert_store` | - |
| [`esp32: enable_exfat`](CONFIGURATION.md#exfat) | exFAT in FatFs (esphome-esp32-platform) | `false` |

## Catalog
- Components:
  - `storage`: the registry of all storages, the worker and the file actions;
    [folder](https://github.com/p1ngb4ck/esphome-storage-interface/tree/main/components/storage),
    [configuration](CONFIGURATION.md#storage), [actions](CONFIGURATION.md#actions-and-conditions),
    [ISO images](CONFIGURATION.md#iso-images)
  - `web_server`: ESPHome's web server with tabs, HTTPS and the raw API;
    [folder](https://github.com/p1ngb4ck/esphome-storage-interface/tree/main/components/web_server),
    [configuration](CONFIGURATION.md#web_server)
  - `web_file_api`: the HTTP file API of the web server;
    [folder](https://github.com/p1ngb4ck/esphome-storage-interface/tree/main/components/web_file_api),
    [configuration](CONFIGURATION.md#web_file_api)
  - `web_file_browser`: the file manager on the web server's page;
    [folder](https://github.com/p1ngb4ck/esphome-storage-interface/tree/main/components/web_file_browser),
    [configuration](CONFIGURATION.md#web_file_browser)
  - `webdav_server`: the storages as a WebDAV drive on the web server's port;
    [folder](https://github.com/p1ngb4ck/esphome-storage-interface/tree/main/components/webdav_server),
    [configuration](CONFIGURATION.md#webdav_server)
  - `web_server_base`: the common base of everything that answers HTTP, handlers added at runtime; no own options;
    [folder](https://github.com/p1ngb4ck/esphome-storage-interface/tree/main/components/web_server_base)
  - `web_server_idf`: the ESP-IDF server below it, with streamed multipart uploads and TLS; no own options;
    [folder](https://github.com/p1ngb4ck/esphome-storage-interface/tree/main/components/web_server_idf)
- Branches:
  - [`main`](https://github.com/p1ngb4ck/esphome-storage-interface/tree/main): the whole topic
  - [`pr/esp32-exfat-fat-volumes`][b-exfat]
  - [`pr/storage`](https://github.com/p1ngb4ck/esphome-storage-interface/tree/pr/storage)
  - [`pr/storage-write-done`](https://github.com/p1ngb4ck/esphome-storage-interface/tree/pr/storage-write-done)
  - [`pr/web-server-idf-file-uploads`][b-uploads]
  - [`pr/web-server-file-api`](https://github.com/p1ngb4ck/esphome-storage-interface/tree/pr/web-server-file-api)
- Needs:
  - always: [esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform) (`esp32`)
  - only with `web_server` and what builds on it:
    [esphome-network](https://github.com/p1ngb4ck/esphome-network) (`network` and its other components you use) and
    [esphome-cert-store](https://github.com/p1ngb4ck/esphome-cert-store) (`cert_store`, loaded also without HTTPS)
  - only with `webdav_server`: [esphome-network](https://github.com/p1ngb4ck/esphome-network) (`network_services`)
- Drivers: [esphome-storage-drivers](https://github.com/p1ngb4ck/esphome-storage-drivers),
  [esphome-usb-drivers](https://github.com/p1ngb4ck/esphome-usb-drivers)
- The package system's part of these components is in
  [esphome-package-manager](https://github.com/p1ngb4ck/esphome-package-manager) (`patches/`).
- All topics together: [`p1ngb4ck/esphome`](https://github.com/p1ngb4ck/esphome) `dev`, installed as the ESPHome (see
  [Branches](#branches))

[b-exfat]: https://github.com/p1ngb4ck/esphome-storage-interface/tree/pr/esp32-exfat-fat-volumes
[b-uploads]: https://github.com/p1ngb4ck/esphome-storage-interface/tree/pr/web-server-idf-file-uploads

---

# Detailed version

One storage interface for ESPHome: SD cards, USB drives, network shares, flash chips and more register with one
registry, are reached by one path scheme (`/sdcard/...`, `/usb/...`, `/nfs/...`) and share one asynchronous worker
for copies, moves, listings and file streams. On top of it: file actions for automations, exFAT, ISO images, and a
file API, a file browser and WebDAV in the web server.

This repository holds the interface itself. The storage drivers are in
[esphome-storage-drivers](https://github.com/p1ngb4ck/esphome-storage-drivers) (SD card, NFS, FTP, S3, SMB, EEPROM /
FRAM / flash, ...) and [esphome-usb-drivers](https://github.com/p1ngb4ck/esphome-usb-drivers) (USB drives, optical
drives).

`esp32` comes from [esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform) (`LOOP_TASK_CORE`,
exFAT, the number of FAT volumes); the branch of its exFAT / FAT volume change (`pr/esp32-exfat-fat-volumes`) is in this
repository.

## Examples

`storage:` alone mounts nothing; a driver registers its storage with it. With an SD card from
esphome-storage-drivers and the web server's file browser:

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-storage-interface@main
    components: [storage, web_server, web_server_base, web_server_idf, web_file_api, web_file_browser]
  - source: github://p1ngb4ck/esphome-esp32-platform@main
    components: [esp32, psram]
  - source: github://p1ngb4ck/esphome-network@main
    components: [network, wifi, mdns]
  - source: github://p1ngb4ck/esphome-cert-store@main
    components: [cert_store]
  - source: github://p1ngb4ck/esphome-storage-drivers@main
    components: [sd_storage, spi, esp_ldo]

psram:

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

storage:

spi:
  clk_pin: GPIO18
  mosi_pin: GPIO21
  miso_pin: GPIO14

sd_storage:
  type: sd_spi
  cs_pin: GPIO13

web_server:
  version: 3

web_file_api:
  max_dir_entries: 64

web_file_browser:
  variant: advanced
```

Use your board's pins. The file browser is then a tab of the web server's page. Write a file from an automation:

```yaml
button:
  - platform: template
    name: Write log line
    on_press:
      - storage.file_append:
          path: /sdcard/log.txt
          content: "pressed"
```

## More

- **[CONFIGURATION.md](CONFIGURATION.md)** - every option of `storage`, all `storage.*` actions with examples,
  exFAT, ISO images, the web server's file API, raw API, file browser, WebDAV and HTTPS.
- Every storage driver documents its own options in its repository's `CONFIGURATION.md`.

## Branches

One branch per change; `main` contains every branch. Base: ESPHome `dev` at `d09d54a773`.

| Branch | Change | Chips | Needs |
|---|---|---|---|
| `pr/esp32-exfat-fat-volumes` | `esp32` exFAT, FAT volume count, VFS max count (1) | all ESP32, ESP-IDF | (2) |
| `pr/storage` | the `storage` component (3) | all ESP32 | (4) |
| `pr/storage-write-done` | `write_done()`: told when a written file is complete (5) | all ESP32 | `pr/storage` |
| `pr/web-server-idf-file-uploads` | `web_server_idf`: multipart uploads for the file API (6) | ESP-IDF | - |
| `pr/web-server-file-api` | `web_server`: `file_api`, `raw_api`, `file_browser` (7) | ESP-IDF, `version: 3` | (8) |

1. `pr/esp32-exfat-fat-volumes`: `esp32` `advanced: enable_exfat` (patched FatFs copy), FAT volume count from the
   configured mounts, VFS max count.
2. Needs `pr/esp32-idf-component-override-path`
   ([esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform)).
3. `pr/storage`: registry, path / filesystem / network / raw storages, the asynchronous worker (jobs, streams),
   `storage.*` actions, PSRAM transfer buffer, change feed, ISO 9660 mount.
4. Needs `pr/esp32-exfat-fat-volumes`, `pr/esp32-loop-task-core`
   ([esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform)).
5. Network storages finish uploads there.
6. Async uploads per handler, an explicit empty file created.
7. `file_browser`: `simple`, or `advanced` with js-fileexplorer.
8. Needs `pr/storage`, `pr/web-server-idf-file-uploads`.

All topics together: [`p1ngb4ck/esphome`](https://github.com/p1ngb4ck/esphome) `dev` is ESPHome with every topic and the
package system. Its components need its own core, so install it as the ESPHome
(`pip install https://github.com/p1ngb4ck/esphome/archive/dev.zip`), not as a source of `external_components`, which
replaces components only.

## License

- ESPHome's own files, also where this repository changes them: the [ESPHome License](LICENSE) (MIT for the Python
  code and everything else, GPLv3 for the C++ runtime files).
- New files written for this repository (new components, their code, tests and documentation): MIT,
  [LICENSE-MIT](LICENSE-MIT).
- Third-party code keeps its own licence:
  - `web_file_browser/file_explorer/`: CubicleSoft js-fileexplorer, MIT (its `LICENSE.txt`).

## Thanks

The advanced file browser is CubicleSoft's [js-fileexplorer](https://github.com/cubiclesoft/js-fileexplorer) (MIT) -
thank you for such a complete widget. Everyone this project builds on:
[ATTRIBUTIONS.md](https://github.com/p1ngb4ck/esphome/blob/dev/ATTRIBUTIONS.md).

## Branch structure

Every branch holds only this topic's components in `components/` (for `external_components`); the ESPHome core and every other component come from the installed ESPHome or from the topic repos named above. Each `pr/` branch holds one part of this topic and says in its `BRANCH.md` what it is based on.
`main` holds all of them.

| Branch | Based on |
|---|---|
| `pr/esp32-exfat-fat-volumes` | `pr/esp32-idf-component-override-path` of p1ngb4ck/esphome-esp32-platform |
| `pr/storage` | `pr/esp32-exfat-fat-volumes`, `pr/esp32-loop-task-core` of p1ngb4ck/esphome-esp32-platform |
| `pr/storage-write-done` | `pr/storage` |
| `pr/web-server-file-api` | `pr/storage`, `pr/web-server-idf-file-uploads` |
| `pr/web-server-idf-file-uploads` | upstream only |
