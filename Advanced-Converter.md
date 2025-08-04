### Advanced Converter (swv.mjs)

An advanced example that adds debugging and exposes multiple custom attributes from cluster 0xfc11. This version is suitable for development, troubleshooting, and deeper integration, providing detailed insight into the incoming Zigbee messages and their structure.

The `swv.mjs` file serves as an external converter for the SONOFF Smart Water Valve (SWV) device. Its primary purpose is to process incoming Zigbee messages, extract relevant attributes, and expose them for use in Zigbee2MQTT and Home Assistant.

The file defines a mapping for the specific Zigbee cluster (0xfc11) and the attributes it contains. When a message is received, the converter extracts the relevant data from the message payload and formats it into a structure that can be easily consumed by Zigbee2MQTT and Home Assistant.

Additionally, the converter includes debugging information, such as the raw message data and the keys/types of the extracted attributes. This information is invaluable for troubleshooting and verifying that the converter is functioning correctly.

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

    // Debug: Publish raw message data as JSON string for troubleshooting
    // This helps developers see exactly what data is being received
    result.fc11_debug = JSON.stringify(msg.data);

    // Debug: Show keys and their types for debugging purposes
    // This helps identify what attributes are available in the message
    if (msg.data && typeof msg.data === "object" && !Array.isArray(msg.data)) {
      result.fc11_keys = Object.keys(msg.data)
        .map((k) => `${k} (${typeof k})`) // Show key name and its type
        .join(", "); // Join all keys into a comma-separated string
    } else {
      result.fc11_keys = "msg.data not object"; // Handle cases where data is not an object
    }

    // Extract custom attributes from the message data
    // Use string keys to access the attributes (important for consistency)
    result.my_20494 = msg.data["20494"]; // Extract attribute 20494
    result.my_20496 = msg.data["20496"]; // Extract attribute 20496

    return result; // Return the converted data including debug info
  },
};

// Export the device definition
export default {
  zigbeeModel: ["SWV"], // Device model identifier from Zigbee
  model: "SWV", // Model name for Zigbee2MQTT
  vendor: "SONOFF", // Manufacturer name
  description: "Custom converter for manufacturer-specific attributes", // Description for UI
  exposes: [
    // Define what attributes are exposed to Home Assistant/MQTT
    e
      .text("my_20494", e.access.STATE) // Read-only text attribute
      .withDescription("Custom attribute 0x20494 from cluster 0xfc11"),
    e
      .text("my_20496", e.access.STATE) // Read-only text attribute
      .withDescription("Custom attribute 0x20496 from cluster 0xfc11"),
    e
      .text("fc11_keys", e.access.STATE) // Debug: Show available keys
      .withDescription("Keys and types from fc11Mapper for debugging"),
    e
      .text("fc11_debug", e.access.STATE) // Debug: Show raw data
      .withDescription("Debug info from fc11Mapper"),
  ],
  fromZigbee: [fc11Mapper], // Array of converters for incoming messages
};
```

### Testing and Debugging

- Reload Zigbee2MQTT after editing the converter.
- Observe exposes in Zigbee2MQTT UI or Home Assistant.
- Check MQTT topics for debug output.
- Use `fc11_keys` and `fc11_debug` to verify correct mapping.

### Best Practices

- Always use string keys for custom attributes.
- Add debug exposes for troubleshooting.
- Keep converter logic simple and focused on the required attributes.
