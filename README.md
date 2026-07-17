# E-Ink BLE Uploader for iOS

A small, dependency-free OEPL RAW image uploader designed for iOS Web Bluetooth
browsers such as [Bluefy](https://bluefy.app/).

It targets the custom `ATC_XXXXXX` firmware in this repository's development
line, using service and characteristic UUID `0x1337`.

## Features

- Bluefy-compatible single-prefix filter (`namePrefix: ATC_`)
- Explicit show-all fallback (`acceptAllDevices: true`)
- Full Bluetooth UUID: `00001337-0000-1000-8000-00805f9b34fb`
- Reads display information with command `0x0005`
- 250 x 128 default canvas
- Image scaling and four-colour quantisation: black, white, yellow and red
- OEPL RAW 2-BPP upload using `0x0064` / `0x0065`
- Block request, per-part ACK/retry and transfer progress logs
- No framework, build step or external runtime dependency

## Use

1. Serve the repository through HTTPS (GitHub Pages is suitable).
2. On iPhone or iPad, open the page in Bluefy, not ordinary Safari.
3. Tap **Scan ATC devices** and choose the required `ATC_XXXXXX` device. If
   Bluefy rejects filtering, use **Show all devices** as a fallback.
4. Select an image or generate the built-in four-colour test pattern.
5. Tap **Upload RAW** and keep Bluefy in the foreground until `00C7` appears.

The current implementation intentionally supports uncompressed RAW uploads
only. It does not send the upstream `0x30` zlib format.

## Protocol

- GATT service/characteristic: `0x1337`
- `0x0002`: fast connection interval
- `0x0003`: slow connection interval
- `0x0005`: display information
- `0x0064`: available-data metadata
- `0x0065`: 230-byte block part
- Notifications `0x00C4` through `0x00C7`: retry, part ACK, block request,
  transfer complete

The implementation was informed by the public ATC BLE OEPL uploader and the
OpenEPaperLink block-transfer protocol, but this UI and source are a focused
implementation for the HS9118/JD four-colour panel port.
