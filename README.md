# TitanForge ESP32-S3 Blynk Camera

A standalone camera-streaming project for an ESP32-S3 board with an OV2640 camera. This repository is intentionally separate from the TitanForge HEXA robot firmware repository.

## Planned features

- Capture JPEG frames from the OV2640 using Espressif's camera driver.
- Serve a local MJPEG stream from the ESP32-S3.
- Show camera connection and stream information in a Blynk Terminal widget.
- Use a Blynk Video Stream widget for an HLS (M3U8) stream supplied by a separate bridge service.

> **Important:** Blynk's Video Stream widget does not directly accept the ESP32's raw MJPEG endpoint. The bridge must convert or package the camera stream into a supported HLS playlist. The ESP32-S3 itself will provide the camera feed; it will not be expected to run a full H.264 encoder.

## Current status

Initial repository setup. The exact camera board model and OV2640 GPIO mapping have not yet been confirmed, so hardware-specific firmware is not included yet.

## Before flashing

1. Confirm the exact ESP32-S3 camera board/module model.
2. Confirm its OV2640 pin mapping (manufacturer pinout or clear board/manual photo).
3. Configure Wi-Fi and Blynk credentials locally. Never commit real credentials.
4. Select and deploy a trusted HLS bridge reachable by the Blynk Video widget.

## Planned structure

- `firmware/` — ESP32-S3 camera firmware.
- `bridge/` — HLS bridge service and deployment notes.
- `docs/` — wiring, Blynk setup, architecture, and testing.
- `include/Secrets.example.h` — placeholder configuration template only.

## Privacy and security

Do not expose an unauthenticated camera stream to the public internet. Keep Wi-Fi passwords, Blynk auth tokens, and bridge credentials out of Git. Use a private network or an authenticated bridge, and only stream video where people have been informed and consented.

## Scope boundary

This repository is independent. It does not modify, replace, or import the existing HEXA robot firmware, its license, or its controller code.
