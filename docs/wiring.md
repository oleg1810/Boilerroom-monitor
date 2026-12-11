# Wiring notes

This document records the connections represented by the current `esphome/monitor.yaml` and the hardware details confirmed during assembly. Check the exact GEN4-ESP32 board revision and connector pinout before making changes.

## Signal connections

| Module | Signal | ESP32-S3 pin | Notes |
|---|---|---:|---|
| AHT20 + BMP280 | SDA | GPIO12 | Shared I²C bus |
| AHT20 + BMP280 | SCL | GPIO11 | Shared I²C bus |
| ZE15-CO | RXD | GPIO16 (ESP TX) | UART 9600, 8N1 |
| ZE15-CO | TXD | GPIO17 (ESP RX) | UART 9600, 8N1 |
| MP-4 | AO | GPIO13 | Through external 1:3 resistor divider |
| MP-4 | DO | GPIO14 | Through Schottky-diode interface |
| PC817 interface | OUT | GPIO7 | Active LOW in firmware |
| ZTS6631 microphone | DATA | GPIO4 | I²S data |
| ZTS6631 microphone | BCLK | GPIO5 | I²S bit clock |
| ZTS6631 microphone | LRCLK / WS | GPIO6 | I²S word select |

## Power and common ground

- The MP-4 module is powered from a separate regulated 5 V supply.
- The ZE15-CO is powered from an external 5 V supply.
- The sensor interfaces and ESP32 require a common low-voltage ground where indicated by the circuit.
- Do not assume that a board pin marked 5V is a suitable power output under every USB/power arrangement. The MP-4 and ZE15-CO are documented here as externally powered.
- Keep the low-voltage electronics isolated from mains wiring.

## MP-4 analog output (AO)

The module AO output is reduced before reaching GPIO13:

`AO -> 4.6 kΩ -> 4.6 kΩ -> GPIO13 -> 4.6 kΩ -> GND`

This produces an approximately 1:3 divider. The ESPHome ADC reading is multiplied by 3 to estimate the voltage at AO. The resistor values and wiring must be checked physically; do not connect AO directly if it can exceed the ESP32 input range.

## MP-4 digital output (DO)

The DO signal uses a Schottky diode interface:
- GPIO14 has an ESP32-side pull-up.
- Diode anode is at GPIO14.
- Diode cathode/banded end is at the MP-4 DO node.
- The comparator's low-going output pulls the ESP input low through the diode.
- ESPHome uses `inverted: true`, so the logical state is active when the comparator output is asserted.
- Firmware suppresses the initial state for 180 seconds, then applies 2 s ON and 10 s OFF delays.

The MP-4 module's red LED is its power indicator; it is not, by itself, evidence of an alarm state.

## ZE15-CO UART

- ESP TX GPIO16 connects to sensor RXD.
- ESP RX GPIO17 connects to sensor TXD.
- Serial format: 9600 baud, 8 data bits, no parity, 1 stop bit.
- The firmware reads 9-byte frames beginning with 0xFF, checks command byte 0x04 and validates the checksum before publishing the concentration.

## Mains presence input

The PC817-based interface reports mains presence to GPIO7:
- The input is active LOW at the ESP32 pin.
- Firmware applies 100 ms ON/OFF filtering.
- The low-voltage side is powered from 3.3 V as tested in this build.

**Safety:** the PC817 module/circuit must provide suitable isolation, creepage, clearance, enclosure and input protection for the actual mains installation. Never work on exposed live mains. A DIY indication is not a certified safety device.

## I²S microphone

ZTS6631 connections:
- DATA -> GPIO4
- BCLK -> GPIO5
- LRCLK/WS -> GPIO6

Configured for 16 kHz, 32-bit samples, right channel.

## Board-specific caveat

The pin assignments above reproduce the project configuration currently captured in this repository. They are not a substitute for the official pinout of the exact GEN4-ESP32 revision. In particular, do not move I²C or UART pins based only on generic ESP32-S3 pin recommendations.
