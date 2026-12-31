# RoboDesk ESP32-S3

Custom board for RoboDesk, based on `bread-compact-wifi-lcd` (simplex I2S,
no audio codec). Bench-verified wiring, 2026-12-31.

Hardware: ESP32-S3 N16R8 (16MB flash, 8MB octal PSRAM),
INMP441 mic, MAX98357A amp, ST7789 240x240 SPI display.

| Function | GPIO |
|---|---|
| Mic WS / SD / SCK | 40 / 41 / 42 (L/R tied to GND, left channel) |
| Amp DIN / BCLK / LRC | 21 / 47 / 48 |
| Display MOSI / CLK / BLK / CS / DC / RES | 8 / 9 / 10 / 11 / 12 / 13 |
| BOOT button | 0 |

Differences from the base board: all audio/display pins remapped to the
table above; LCD variant ST7789 240x240 (base default 240x320);
built-in LED disabled (GPIO48 is the amp LRC here); lamp MCP tool
disabled (no lamp wired). No other logic changes.
