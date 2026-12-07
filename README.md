# jong-chang

Independent iOS developer, based in Japan.

I design and maintain **[COSCAM](https://github.com/jong-chang/coscam-ios)**, an unofficial iPhone camera app that fires Godox A2 flashes in sync over Bluetooth LE and captures RAW (DNG).

- Multi-flash timing with per-unit latency compensation and clock alignment
- A conservative fire policy: failed Time / Take commands are never re-sent
- Post-capture retouch on device with MediaPipe and Depth Anything V2 Small
- 728 passing host-test checks (plus one documented expected failure), with multi-flash capture qualified on `iPhone19,7`

COSCAM is a personal prototype, published under the Apache License 2.0. It is not affiliated with Godox.

- Project: [github.com/jong-chang/coscam-ios](https://github.com/jong-chang/coscam-ios)
- Release: [v0.31.1](https://github.com/jong-chang/coscam-ios/releases/tag/v0.31.1)
- X: [@JONG_chang](https://x.com/JONG_chang)
