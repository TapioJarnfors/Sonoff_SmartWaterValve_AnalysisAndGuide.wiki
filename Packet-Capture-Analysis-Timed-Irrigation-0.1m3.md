### Event Timeline for Timed Irrigation 0.1 m³/h (Mapped to Packet Captures)

_Summary: This section presents the event sequence for a timed irrigation cycle at 0.1 m³/h, with a focus on how the system tracks cycles, timing, and flow at this intermediate rate._

Wireshark captures show the following sequence of events for a timed irrigation cycle, confirming the system's operation as per the CSV-defined parameters:
Wireshark file name: `20250713_TimedCapture_080706_0.1Flow.pcapng`
Parameters for this capture:

- **Flow Rate**: 0.1 m³/h
- **Number of individual cycles**: 8 times
- **Time for irrigation as Valve OPEN**: 7 seconds
- **Time between cycles**: 6 seconds

| Frame | Attribute | Event                         | Critical Observations                                   |
| ----- | --------- | ----------------------------- | ------------------------------------------------------- |
| 14    | `0x5008`  | **Write to valve**: 8 / 7 / 6 | {0xa, 0x0, 0x8, 0x0, 0x0, 0x0, 0x7, 0x0, 0x0, 0x0, 0x6} |
| 20    | `0x5009`  | Valve reports empty string    | {0xa, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0} |
| 22    | `0x5008`  | Valve reports as configured   | {0xa, 0x1, 0x8, 0x0, 0x0, 0x0, 0x7, 0x0, 0x0, 0x0, 0x6} |
| 24    | `0x0000`  | **Valve OPENED**              | Irrigation start trigger                                |
| 26    | `0x5007`  | Valve reports: 0              |                                                         |
|       | `0x500d`  | **Start time**: 1752412317    | 2025-07-13 03:31:57 UTC                                 |
|       | `0x5010`  | Valve reports: 0              |                                                         |
| 72    | `0x0000`  | Flow: 0.1 m³/h (1)            | Current flow rate                                       |
| 92    | `0x5006`  | Valve reports: 8              |                                                         |
|       | `0x5007`  | Valve reports: 0              |                                                         |
| 94    | `0x0000`  | **Valve CLOSED**              | Irrigation stop                                         |
| 96    | `0x500e`  | **End time**: 1752412324      | 1752412324 (2025-07-13 03:32:04 UTC)                    |
| 98    |           | Valve reports: Too low Flow   | Indication of successful closed state?                  |
| 147   | `0x5008`  | Valve reports: 8 / 7 and 6    | and second cycle as 0x2                                 |
|       |           |                               | {0xa, 0x2, 0x8, 0x0, 0x0, 0x0, 0x7, 0x0, 0x0, 0x0, 0x6} |
| 149   | `0x0000`  | **Valve OPENED**              | Irrigation start trigger                                |
| 151   | `0x500d`  | **Start time**: 1752412330    | 2025-07-13 03:32:10 UTC                                 |
| 183   | `0x0000`  | Flow: 0.1 m³/h (1)            | Current flow                                            |
| 201   | `0x5006`  | Valve reports: 8              |                                                         |
|       | `0x5007`  | Valve reports: 0              |                                                         |
| 203   | `0x0000`  | **Valve CLOSED**              | Irrigation stop                                         |
| 205   | `0x500e`  | **End time**: 1752412337      | 2025-07-13 03:32:17 UTC                                 |
| 208   |           | Valve reports: Too low Flow   | Indication of successful closed state?                  |
| 259   | `0x5008`  | Valve reports: 8 / 7 and 6    | and third cycle as 0x3                                  |
|       |           |                               | {0xa, 0x3, 0x8, 0x0, 0x0, 0x0, 0x7, 0x0, 0x0, 0x0, 0x6} |
| 261   | `0x0000`  | **Valve OPENED**              | Irrigation start trigger                                |
| 263   | `0x500d`  | **Start time**: 1752412343    | 2025-07-13 03:32:23 UTC                                 |
| 259   | `0x0000`  | Flow: 0.1 m³/h (1)            | Current flow                                            |
| 201   | `0x5006`  | Valve reports: 8              |                                                         |
|       | `0x5007`  | Valve reports: 0              |                                                         |
| .     |           |                               |                                                         |
| .     |           |                               |                                                         |
| .     |           |                               |                                                         |
| 420   | `0x500f`  | Valve reports: 3              |                                                         |
| .     |           |                               |                                                         |
| .     |           |                               |                                                         |
| .     |           |                               |                                                         |
| 769   | `0x500f`  | Valve reports: 4              |                                                         |
