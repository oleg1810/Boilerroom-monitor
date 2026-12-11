# Boilerroom Monitor

ESPHome-based boiler-room monitoring node built around the **4D Systems GEN4-ESP32 16MB (ESP32-S3-R8N16)**.

The node publishes environmental, gas, sound and mains-presence measurements to Home Assistant through the ESPHome native API. A small ESPHome web server is also enabled for local inspection.

## Hardware and sensors

| Device | Measurement / function | ESP32-S3 connection |
|---|---|---|
| AHT20 | Room temperature and relative humidity | I²C |
| BMP280 | Atmospheric pressure | I²C, address 0x77 |
| Winsen ZE15-CO | Carbon monoxide concentration, ppm | UART, 9600 8N1 |
| MP-4 module | Methane sensor analog output (AO) | GPIO13, ADC |
| MP-4 module | Methane comparator output (DO) | GPIO14 |
| ZTS6631 | I²S microphone; peak and RMS sound level | GPIO4 DATA, GPIO5 BCLK, GPIO6 LRCLK |
| PC817 optocoupler interface | 230 V mains-present indication | GPIO7 |
| ESP32-S3 | Wi-Fi connectivity and ESPHome | onboard |

The current YAML assigns I²C to SDA=GPIO12 and SCL=GPIO11, and ZE15-CO UART to TX=GPIO16 / RX=GPIO17. See [Wiring](docs/wiring.md). Pin assignments describe the configuration captured in this repository; verify the physical board revision and wiring before reusing it.

## Repository layout

- `esphome/monitor.yaml` — ESPHome node configuration.
- `esphome/secrets.yaml.example` — placeholder secrets file.
- `common/wifi_global.yaml.example` — example Wi-Fi package included by the node.
- `docs/wiring.md` — connection notes and electrical interfaces.
- `docs/sensors.md` — sensor behavior and interpretation.
- `docs/gen4-esp32-board.md` — GEN4-ESP32 pin reference and photos.

## Installation

1. Install ESPHome and add this repository's `esphome/monitor.yaml` to your ESPHome configuration.
2. Copy `esphome/secrets.yaml.example` to `esphome/secrets.yaml` and enter your own values.
3. Copy `common/wifi_global.yaml.example` to `common/wifi_global.yaml` and configure Wi-Fi credentials and any local priority substitutions required by your setup.
4. Check that the include paths resolve relative to the ESPHome configuration directory. If your ESPHome installation uses a different directory layout, adjust the paths accordingly.
5. Compile and install the firmware, then add the node to Home Assistant using the ESPHome integration.

The configuration deliberately references secrets with `!secret`. **Do not commit your real Wi-Fi credentials, API encryption key, or OTA password.**

## Home Assistant entities

The configuration exposes:
- Boiler-room temperature and humidity.
- Boiler-room pressure (converted from hPa to mmHg, with a configured offset).
- Carbon monoxide concentration from ZE15-CO.
- Methane analog voltage and digital threshold state.
- Microphone peak and RMS sound levels.
- Mains 230 V presence.
- Wi-Fi signal strength.
- A restart button.

Entity names are defined in the YAML. Home Assistant may add the device name or entity IDs according to its naming rules.

## Important notes

- The MP-4 analog output is attenuated by an external resistor divider before reaching the ESP32 ADC. Do not connect a potentially 5 V AO signal directly to an ESP32 input.
- The MP-4 digital output uses an external Schottky-diode interface and the ESPHome GPIO input is inverted.
- The ZE15-CO parser checks the frame start, command byte and checksum before publishing a value.
- The microphone values are relative digital sound-level readings, not calibrated dB SPL measurements.
- The pressure conversion and offset are installation-specific calibration settings, not universal BMP280 corrections.
- The MP-4 is a heated gas sensor. Allow its warm-up/stabilization time and do not treat this DIY monitor as a certified life-safety gas alarm.
- The mains-presence circuit must preserve proper galvanic isolation and enclosure safety. Never connect mains voltage directly to the ESP32 board.

## License

No license has been selected yet. Until a license is added, the repository is publicly viewable but reuse is not automatically granted.
