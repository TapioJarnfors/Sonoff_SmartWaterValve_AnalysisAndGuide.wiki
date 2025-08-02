## The overall timeline is structured to reflect the sequence of events during the irrigation cycles, including valve operations, flow measurements, and system responses.

---

_Summary: The above section provides a concise overview of the most important workflow patterns, attribute structures, and their meanings. Refer to this before analyzing the detailed event timelines below._

---

### Event Timeline for Quantitative Irrigation

_Summary: This section presents a step-by-step timeline of a typical quantitative irrigation cycle, showing how the valve and controller interact, and which attributes are reported at each stage. Use this as a reference for understanding the sequence of events and expected attribute changes during a quantitative cycle._

```mermaid
sequenceDiagram
    autonumber
    participant Valve
    participant Controller

    Note over Valve,Controller: ... from previous cycle ...
    Valve-->>Controller: Valve closed
    Valve-->>Controller: "Too Low Flow" indication

    Note over Valve,Controller: === Valve Settings for new cycle ===
    Controller->>Valve: Write irrigation settings (1 cycle, 3L)
    Valve-->>Controller: Confirm settings to controller

    Note over Valve,Controller: === Irrigation cycle ===
    Valve-->>Controller: Valve opened
    Valve-->>Controller: Report Accumulated flow and a start time
    Valve-->>Controller: Report Flow in m³/h
    Valve-->>Controller: Report Accumulated flow after every liter
    Valve-->>Controller: Report Cumulative flow after every liter
    Valve-->>Controller: ... report until the capacity is reached ...

    Note over Valve,Controller: === End of Cycle ===
    Valve-->>Controller: Valve closed
    Valve-->>Controller: Report Accumulated Flow
    Valve-->>Controller: Report Elapsed time in seconds

    Note over Valve,Controller: === Start of new cycle ===
```

## Detailed Event Timelines from Wireshark Captures

### Event Timeline for Quantitative Irrigation (Mapped to Packet Captures)

_Summary: The following table maps each event in a quantitative irrigation cycle to its corresponding packet capture frame, attribute, and any critical observations. This helps verify that the system operates as expected and provides a reference for troubleshooting or further analysis._

Wireshark captures show the following sequence of events for a quantitative irrigation cycle, confirming the system's operation as per the defined attributes:

| Frame | Attribute | Event                                    | Critical Observations                                   |
| ----- | --------- | ---------------------------------------- | ------------------------------------------------------- |
| 1407  | `0x0000`  | Valve closed (previous cycle)            |                                                         |
| 1409  | `0x500e`  | End time: 2025-07-12 19:36:27            |                                                         |
| 1412  |           | Valve reports: Too low Flow              | Indication of successful closed state?                  |
| 1469  | `0x5009`  | **Write to valve**: 1 cycle, 3L capacity | Matches CSV structure                                   |
|       |           |                                          | {0xa, 0x0, 0x1, 0x0, 0x0, 0x0, 0x3, 0x0, 0x0, 0x0, 0x1} |
| 1475  | `0x5008`  | Valve reports empty string:              | {0xa, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0} |
| 1477  | `0x5009`  | Valve reports: 1 cycle, 3L capacity      | Matches CSV structure                                   |
|       |           |                                          | {0xa, 0x1, 0x1, 0x0, 0x0, 0x0, 0x3, 0x0, 0x0, 0x0, 0x1} |
| 1479  | `0x0000`  | **Valve OPENED**                         | Irrigation start trigger                                |
|       |           | Valve reports: 0L accumulated            |                                                         |
| 1481  | `0x500d`  | **Start time**: 2025-07-12 19:36:37      |                                                         |
| 1551  | `0x0000`  | Flow: 0.4 m³/h (4)                       | Current flow                                            |
| 1576  | `0x500f`  | Valve reports accumulated amount 57 l    |                                                         |
| 1592  | `0x5007`  | Valve reports: 1L accumulated            |                                                         |
| 1613  | `0x500f`  | Valve reports accumulated amount 58 l    |                                                         |
| 1629  | `0x5007`  | Valve reports: 2L accumulated            | Matches configured capacity                             |
| 1641  | `0x5006`  | Value=20                                 | Duration of irrigation                                  |
|       | `0x5007`  | Valve reports 2L accumulated flow        |                                                         |
| 1643  | `0x0000`  | **Valve CLOSED**                         | Irrigation stop                                         |
| 1645  | `0x500e`  | **End time**: 2025-07-12 19:36:56        | **Duration: 19 sec**                                    |
| 1648  |           | Valve reports: Too low Flow              | Indication of successful closed state?                  |
| 1738  | `0x5009`  | Write to valve settings for next cycle   | Start of next cycle preparation                         |
