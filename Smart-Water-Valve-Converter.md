## 1. Introduction

**Operation Environment**

- **Zigbee2MQTT Version**: 1.35.0 (Commit: 1f0c3b2, 2025-07-02)
- **Home Assistant**: Core 2025.7.3, OS 16.0
- **Hardware**:
  - Coordinator: Sonoff ZBDongle-E
  - Sniffer: nRF52840 Dongle (Zigbee channel 25)
  - Device: Zigbee smart water valve (Firmware: [1.0.4]), link: https://www.zigbee2mqtt.io/devices/SWV.html
- **Wireshark**: 4.0.6

This guide demonstrates how to create an external converter for a Zigbee device with manufacturer-specific attributes, using Wireshark and Zigbee2MQTT logs for development and testing.
The custom converter's main job is to extract and parse relevant information from the Zigbee messages received by Zigbee2MQTT (such as attribute reports or read responses), then format and expose that data in a way that Zigbee2MQTT and Home Assistant can use. It acts as a bridge between the raw Zigbee payload and the structured data you want to see and use in your automations and UI.

## 2. Workflow Overview

1. Capture Zigbee traffic with Wireshark.
2. Identify custom cluster and attribute IDs.
3. Find matching entries in Zigbee2MQTT logs.
4. Write and test the external converter.
5. Debug and verify exposes in Zigbee2MQTT/Home Assistant.

## 3. Example: SONOFF Smart Water Valve

### Quick Start

1. Copy `swv.mjs` to `/opt/zigbee2mqtt/external_converters/`.
2. Restart Zigbee2MQTT: Check MQTT topic zigbee2mqtt/<FRIENDLY_NAME>/fc11_debug for raw data.
3. Follow the logs and debug information to refine your converter.

### Step 1: Wireshark Capture

Using Wireshark with nRF52840 sniffer to capture raw Zigbee traffic and identify manufacturer-specific cluster and attribute IDs.

```
ClusterID: 0xfc11 (decimal 64529)
AttributeID: 0x20494 (decimal 132244)
Source Address: 0xE639 (hex), 58937 (decimal)
Raw Zigbee Data: 08750a0d5023c2aa8b68 (hex)
Attribute Value: 1753868935 (decimal), 0x68A9B7C7 (hex)
```

### Step 2: Zigbee2MQTT Logs

Correlating Wireshark captures with Zigbee2MQTT log entries to understand message processing flow.

```
Received payload: clusterID=64529 (0xfc11), address=58937,
data '{"20494":1753868935, "20496":0}'
```

**Log with Hex Reference:**

```
Received payload: clusterID=64529 (0xfc11 hex), address=58937 (0xE639 hex), data '{"20494":1753868935, "20496":0}'
```

### The screenshot with Wireshark capture + zigbee2mqtt log
Below the screenshot with Wireshark capture + zigbee2mqtt log with markings of related entries

<img width="1280" height="720" alt="Frame111pptx" src="https://github.com/user-attachments/assets/c0d6f9fa-2aff-429c-9414-cbf0ac81d7b3" />

Upper part is a screenshot from Wireshark captured frame number 111
Lines on black as following
* **zh:ember:ezsp:**     This is a low-level log from the Zigbee radio (Ember chip) showing a raw Zigbee message received
* **zh:controller:**     This is the zigbee-herdsman controller parsing the raw message
* **z2m:mqtt:**     This is Zigbee2MQTT publishing the processed data to MQTT published data for your smart home system
