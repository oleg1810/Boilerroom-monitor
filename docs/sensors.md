# Sensors and measurements

## AHT20 — temperature and humidity

- ESPHome platform: `aht10`, variant `AHT20`.
- Publishes boiler-room temperature and relative humidity.
- Update interval: 60 seconds.
- Shares the I²C bus with the BMP280.

## BMP280 — atmospheric pressure

- ESPHome platform: `bmp280_i2c`.
- Configured I²C address: `0x77`.
- Update interval: 60 seconds.
- Pressure is converted from hPa to mmHg using a factor of 0.750062, then adjusted by an installation-specific offset of -1.2 mmHg.

The offset is a local calibration choice. Recalibrate against a trusted reference if the sensor, location or enclosure changes.

## Winsen ZE15-CO — carbon monoxide

- UART: 9600 baud, 8N1.
- ESPHome publishes a template sensor named **Carbon Monoxide Stable2**, in ppm, with one decimal place.
- A custom parser collects 9-byte frames, looks for start byte 0xFF, checks command byte 0x04 and validates the checksum.
- The raw concentration is read from frame bytes 4 and 5. The decimal scale is selected using frame byte 3: 1 means divide by 10; 2 means divide by 100.

This parser reflects the frame format used by this installation. Confirm the exact sensor protocol and output mode against the module documentation before adapting it to another ZE15-CO variant.

## MP-4 — methane module

### Analog channel

- AO is connected to GPIO13 through an external 1:3 resistor divider.
- ADC attenuation: 12 dB.
- Sample interval: 1 second.
- Firmware multiplies the divided voltage by 3 to estimate the module AO voltage.
- Entity: **Methane AO**, volts.

The AO voltage is a sensor/module signal, not a calibrated methane concentration. Converting it to ppm requires the correct sensor calibration curve, load resistance, heater conditions, environmental compensation and calibration gas.

### Digital channel

- DO is connected to GPIO14 through a Schottky-diode interface.
- Input pull-up and inversion are enabled.
- First 180 seconds after boot are suppressed.
- ON delay: 2 seconds; OFF delay: 10 seconds.
- Entity: **Methane DO**.

This is the module comparator state, not a quantitative concentration reading. The threshold depends on the module's comparator adjustment and calibration.

## ZTS6631 — I²S microphone

- Sample rate: 16 kHz.
- Sample width: 32 bit.
- Channel: right.
- Measurement duration: 1 second.
- Entities: **Microphone Peak** and **Microphone Average** (RMS).

These are relative digital sound-level readings from the configured ESPHome sound-level component. They are not calibrated sound-pressure levels (dB SPL), and should not be used for regulatory noise measurements without calibration.

## PC817 — mains presence

- Binary sensor: **Mains 230V Present**.
- GPIO7, active LOW at the ESP32 input.
- 100 ms ON/OFF filtering.

It indicates the state detected by the optocoupler interface. It does not measure mains voltage quality, frequency or phase, and it is not a certified electrical safety monitor.

## Wi-Fi and maintenance

- **WiFi MONITOR** reports Wi-Fi RSSI every 60 seconds.
- **Z-Restart MONITOR** restarts the ESPHome node.

## General limitations

This is a home-automation monitoring project, not certified gas detection, fire protection, occupational exposure monitoring or electrical protection equipment. Keep certified alarms and protective devices in service.
