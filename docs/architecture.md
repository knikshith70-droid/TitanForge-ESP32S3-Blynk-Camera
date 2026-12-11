# Streaming architecture

## Data path

1. OV2640 captures JPEG frames.
2. ESP32-S3 serves an MJPEG stream over the local network.
3. A separate bridge ingests that feed and produces an HLS playlist (`.m3u8`).
4. Blynk Video Stream displays the HLS URL.
5. Blynk Terminal displays text status such as camera online/offline, local camera address, bridge status, and HLS URL.

## Why a bridge is required

The Blynk Video Stream widget expects a supported video URL such as HLS/M3U8 or MP4; a raw MJPEG endpoint is not a compatible substitute. The bridge is therefore a separate service, not something the ESP32-S3 camera firmware should pretend to provide.

## Network and privacy requirements

- The camera's MJPEG endpoint should remain LAN-only unless protected by authentication.
- The HLS endpoint must be reachable by the Blynk video player in the intended deployment.
- Do not publish camera credentials, Wi-Fi credentials, or Blynk auth tokens in this repository.
- Avoid forwarding the ESP32 camera's HTTP port directly to the public internet.

## Hardware-specific work still required

The OV2640 GPIO map differs between ESP32-S3 camera boards. Firmware must not be finalized until the exact board model or manufacturer pinout is available.
