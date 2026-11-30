# Orthosie-I BLE TPMS Demonstrator

An ESP32-C3 firmware example that listens for BLE advertisements from up to four compatible tyre pressure monitoring sensors (TPMS). It prints decoded readings to the serial monitor and serves a small status page and JSON endpoint over Wi-Fi.

The project is intended as a starting point for evaluation with the Würth Elektronik Orthosie-I radio module (order code 2617011022000) on a suitable carrier or evaluation board. The supplied PlatformIO configuration currently selects the generic `esp32-c3-devkitc-02` target. Check the Orthosie-I hardware and programming interface on your board before flashing; you may need to change the PlatformIO board or upload settings.

## What it reports

For each configured sensor, the sketch reports temperature, pressure in kPa and bar, battery value, alarm state, and BLE RSSI. It exposes:

- A browser page at `http://<device-ip>/`
- A JSON response at `http://<device-ip>/data`
- Serial output at 115200 baud

The decoder expects the manufacturer data layout used by the compatible BLE TPMS sensors for which this example was written. It is not a general decoder for every TPMS brand or protocol.

## Hardware and software

- Würth Elektronik Orthosie-I module (2617011022000) and a carrier/evaluation board that provides the required power and programming interface, or a compatible ESP32-C3 development board for initial testing
- PlatformIO IDE or PlatformIO Core with the Espressif32 platform
- Up to four compatible BLE TPMS sensors
- A 2.4 GHz Wi-Fi network

Orthosie-I is based on an ESP32-C3 and is supplied without application firmware. See the [Würth Elektronik Orthosie-I product page](https://www.we-online.com/en/components/products/ORTHOSIE-I) and the [Orthosie-I user manual](https://www.we-online.com/components/products/manual/UM_Orthosie-I_2617011022000%20%28rev1.2%29.pdf) for module, board, and programming details.

## Build and configure

1. Open this project folder in PlatformIO.
2. In `src/main.cpp`, replace `YOUR_WIFI_SSID` and `YOUR_WIFI_PASSWORD` with the Wi-Fi credentials for your test network. Do not commit real credentials to a public repository.
3. Find each TPMS sensor's BLE address with a BLE scanner, then replace the four example addresses in `knownAddresses[]` with the addresses of your sensors. The sensor order in the array determines the displayed sensor number.
4. Confirm that `platformio.ini` matches your board and upload interface. The provided `esp32-c3-devkitc-02` profile is a generic ESP32-C3 development board setting, not a validated Orthosie-I evaluation-board profile.
5. Build and upload the firmware. Open the serial monitor at 115200 baud.
6. Find the device IP address in the serial output and open `http://<device-ip>/` in a browser. Append `/data` to view the JSON endpoint.

## MQTT status

The source contains an MQTT publish call and PubSubClient dependency, but the MQTT server setup and reconnect logic are commented out in this snapshot. As supplied, MQTT publishing is not operational; the working outputs are the serial monitor and HTTP endpoints. Configure and enable the MQTT connection before relying on it.

## Repository contents

- `src/main.cpp` — BLE scanning, TPMS decoding, web page, and JSON endpoint
- `platformio.ini` — PlatformIO target and dependency configuration
- `partitions_custom.csv` — ESP32-C3 partition table

## Safety and use

This is an evaluation example, not a certified vehicle safety system. Validate the decoded readings and behavior with your specific sensors and hardware before use. Würth Elektronik product names and trademarks belong to their respective owners.
