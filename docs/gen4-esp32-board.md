# GEN4-ESP32 board reference

This page collects the reference images currently stored in the companion repository
[oleg1810/free_exchange](https://github.com/oleg1810/free_exchange).

## Pin information supplied for the board

The following pin assignments are transcribed from the project notes. They are reference information, not a substitute for checking the exact board revision and connector labels.

### Power, fault and UART signals

| Pin | Signal | Description |
|---:|---|---|
| 15 | Vin | Voltage input, 5–12 V DC |
| 5, 14 | GND | Ground |
| 1 | 3.0 V output | 3.0 V supply output |
| 3 | Sensor fault output | 1 Hz, 10% duty cycle |
| 4 | Reserved | — |
| 6 | Reserved | — |
| 7 | UART RXD | TTL, 3 V level |
| 8 | UART TXD | TTL, 3 V level |
| 9 | Reserved | — |

### Analog-output signals

| Pin | Signal | Description |
|---:|---|---|
| 1 | Analog output | 0.4–2.0 V corresponds to 0–500 ppm |
| 2, 4, 11 | NC | Not connected |
| 12, 13 | Reserved | — |

**Pin-numbering ambiguity:** PIN1 appears in both supplied lists, once as the 3.0 V output and once as the analog output. Both entries are retained as provided; confirm whether they refer to separate connectors or whether one pin number needs correction before wiring. PIN4 is also listed as reserved in the first list and NC in the analog-output list.

## Reference images

The images are embedded from the companion repository; they are not duplicated in this repository.

### Image 1

![Reference image 1](https://raw.githubusercontent.com/oleg1810/free_exchange/main/H21d4cbb04fa94c3ca4fc0624f27e6f1dH.webp)

### Image 2

![Reference image 2](https://raw.githubusercontent.com/oleg1810/free_exchange/main/Hb8bba01cff674cf9b79b61a06a86ef62o.webp)

### Screenshot — 9 December 2026, 14:18

![Screenshot from 2026-12-09 14-18-03](https://raw.githubusercontent.com/oleg1810/free_exchange/main/Screenshot%20from%202026-12-09%2014-18-03.png)

### Screenshot — 9 December 2026, 14:35

![Screenshot from 2026-12-09 14-35-11](https://raw.githubusercontent.com/oleg1810/free_exchange/main/Screenshot%20from%202026-12-09%2014-35-11.png)

### Screenshot — 11 December 2026, 14:51

![Screenshot from 2026-12-11 14-51-30](https://raw.githubusercontent.com/oleg1810/free_exchange/main/Screenshot%20from%202026-12-11%2014-51-30.png)

### Pinout image

![Pinout image](https://raw.githubusercontent.com/oleg1810/free_exchange/main/pinout-image-6-1536x1536.png)

## Source

All images and the original files are available in
[oleg1810/free_exchange](https://github.com/oleg1810/free_exchange).
