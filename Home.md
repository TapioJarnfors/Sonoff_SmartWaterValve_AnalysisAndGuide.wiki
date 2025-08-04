# Home

Welcome to the Sonoff Smart Water Valve Analysis Wiki!

This wiki provides two main resources for advanced users and developers working with the Sonoff Smart Water Valve and Zigbee2MQTT:

---

## [Sonoff Smart Valve - Event Timeline Analysis](Sonoff-Smart-Valve---Event-Timeline-Analysis)

This section offers a detailed analysis of the event timeline for the Sonoff Smart Valve, focusing on both quantitative and timed irrigation cycles. The analysis is based on packet captures, highlighting key events and their corresponding attributes.

**Key Workflow Insights:**  
Summarizes the most important findings and attribute behaviors observed during the analysis. It provides a high-level overview of how the valve operates, how configuration attributes are structured, and what to expect from key attributes during different irrigation modes. Reviewing this section first will help you understand the main patterns before diving into the detailed event timelines and tables.

---

## [Custom Attribute Converter Guide](Zigbee2MQTT-Custom-Attribute-Converter-for-Smart-Water-Valve)

This guide demonstrates how to create an external converter for a Zigbee device with manufacturer-specific attributes, using Wireshark and Zigbee2MQTT logs for development and testing.  
The custom converter's main job is to extract and parse relevant information from the Zigbee messages received by Zigbee2MQTT (such as attribute reports or read responses), then format and expose that data in a way that Zigbee2MQTT and Home Assistant can use. It acts as a bridge between the raw Zigbee payload and the structured data you want to see and use in your automations and UI.

---

Use the sidebar or the links above to navigate to the section you are interested in.