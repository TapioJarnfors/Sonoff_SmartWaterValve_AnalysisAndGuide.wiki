### Basic Converter (swv_basic.mjs)

A minimal example showing how to expose manufacturer-specific attributes from cluster 0xfc11 using a simple external converter. This version focuses only on the essential mapping of custom attributes for easy integration and educational clarity.

```javascript
// Import the exposes library from zigbee-herdsman-converters
// This provides the building blocks for defining device capabilities
import exposes from "zigbee-herdsman-converters/lib/exposes";
const e = exposes;

// Define the converter for cluster 0xfc11 (manufacturer-specific cluster)
const fc11Mapper = {
  cluster: "64529", // Cluster ID in decimal (0xfc11 = 64529)
  type: ["attributeReport", "readResponse"], // Types of Zigbee messages to handle
  convert: (model, msg, publish, options, meta) => {
    const result = {}; // Object to store the converted attributes

    // Extract custom attributes from the message data
    // Check if msg.data exists before accessing properties to avoid errors
    result.watering_start = msg.data ? msg.data["20493"] : undefined; // Attribute 0x500d
    result.watering_stop = msg.data ? msg.data["20494"] : undefined; // Attribute 0x500e

    return result; // Return the converted data
  },
};

// Export the device definition
export default {
  zigbeeModel: ["SWV"], // Device model identifier from Zigbee
  model: "SWV", // Model name for Zigbee2MQTT
  vendor: "SONOFF", // Manufacturer name
  description: "Minimal custom converter for SWV", // Description for UI
  fromZigbee: [fc11Mapper], // Array of converters for incoming messages
  exposes: [
    // Define what attributes are exposed to Home Assistant/MQTT
    e
      .text("watering_start", e.access.STATE) // Read-only text attribute
      .withDescription("Custom attribute 0x500d (20493) from cluster 0xfc11"),
    e
      .text("watering_stop", e.access.STATE) // Read-only text attribute
      .withDescription("Custom attribute 0x500e (20494) from cluster 0xfc11"),
  ],
  meta: {}, // Additional metadata (empty for this simple example)
};
```
