### Event Timeline for Timed Irrigation 0.3 m³/h (Mapped to Packet Captures)

_Summary: Here, the event timeline for a 0.3 m³/h timed irrigation cycle is shown, enabling direct comparison with other flow rates and helping to spot any unique behaviors or attribute changes._

Parameters for this capture are same except the flow is 0.3 Wireshark captures show the following sequence of events for a timed irrigation cycle:
Wireshark file name: `20250713_TimedCapture_080706_0.3Flow.pcapng`

Parameters for this capture:

- **Flow Rate**: 0.3 m³/h
- **Number of individual cycles**: 8 times
- **Time for irrigation as Valve OPEN**: 7 seconds
- **Time between cycles**: 6 seconds
  Idea is to compare the 0.1 and 0.3 flow rates to see if there are any differences in behavior.

| Frame | Attribute | Event                         | Critical Observations                                   |
| ----- | --------- | ----------------------------- | ------------------------------------------------------- |
| 14    | `0x5008`  | **Write to valve**: 8 / 7 / 6 | {0xa, 0x0, 0x8, 0x0, 0x0, 0x0, 0x7, 0x0, 0x0, 0x0, 0x6} |
| 20    | `0x5009`  | Valve reports empty string    | {0xa, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0} |
| 22    | `0x5008`  | Valve reports as configured   | {0xa, 0x1, 0x8, 0x0, 0x0, 0x0, 0x7, 0x0, 0x0, 0x0, 0x6} |
| 24    | `0x0000`  | **Valve OPENED**              | Irrigation start trigger                                |
| 26    | `0x5007`  | Valve reports: 0              |                                                         |
|       | `0x500d`  | **Start time**: 1752416808    | 2025-07-13 04:46:48 UTC                                 |
|       | `0x5010`  | Valve reports: 1              | [different for earlier 0.1 m3 / h flow]                 |
| 66    | `0x0000`  | Flow: 0.3 m³/h (3)            | Current flow                                            |
| 82    | `0x500f`  | Valve reports: 6              |                                                         |
| 100   | `0x5006`  | Valve reports: 8              |                                                         |
|       | `0x5007`  | Valve reports: 0              |                                                         |
| 102   | `0x0000`  | **Valve CLOSED**              | Irrigation stop                                         |
| 104   | `0x500e`  | **End time**: 1752416815      | 1752416815 (2025-07-13 04:46:55 UTC)                    |
| 130   |           | Valve reports: Too low Flow   | Indication of successful closed state?                  |
| 159   | `0x5008`  | Valve reports: 8 / 7 and 6    | and second cycle as 0x2                                 |
|       |           |                               | {0xa, 0x2, 0x8, 0x0, 0x0, 0x0, 0x7, 0x0, 0x0, 0x0, 0x6} |
| 161   | `0x0000`  | **Valve OPENED**              | Irrigation start trigger                                |
| 151   | `0x500d`  | **Start time**: 1752416821    | 2025-07-13 04:47:01 UTC                                 |
| 195   | `0x0000`  | Flow: 0.3 m³/h (3)            | Current flow                                            |
| 213   | `0x5006`  | Valve reports: 8              |                                                         |
|       | `0x5007`  | Valve reports: 0              |                                                         |
| 215   | `0x0000`  | **Valve CLOSED**              | Irrigation stop                                         |
| 217   | `0x500e`  | **End time**: 1752416828      | 1752416828 (2025-07-13 04:47:08 UTC)                    |
| 219   |           | Valve reports: Too low Flow   | Indication of successful closed state?                  |
| 260   | `0x5008`  | Valve reports: 8 / 7 and 6    | and third cycle as 0x3                                  |
|       |           |                               | {0xa, 0x3, 0x8, 0x0, 0x0, 0x0, 0x7, 0x0, 0x0, 0x0, 0x6} |
| 270   | `0x0000`  | **Valve OPENED**              | Irrigation start trigger                                |
| 272   | `0x500d`  | **Start time**: 1752416834    | 2025-07-13 04:47:14 UTC                                 |
| 304   | `0x0000`  | Flow: 0.3 m³/h (3)            | Current flow                                            |
| 320   | `0x500f`  | Valve reports: 7              |                                                         |
| 338   | `0x5006`  | Valve reports: 8              |                                                         |
|       | `0x5007`  | Valve reports: 0              |                                                         |
| .     |           |                               |                                                         |
| .     |           |                               |                                                         |
| .     |           |                               |                                                         |
| 541   | `0x500f`  | Valve reports: 8              |                                                         |
| .     |           |                               |                                                         |
| .     |           |                               |                                                         |
| .     |           |                               |                                                         |
| 680   | `0x500f`  | Valve reports: 9              |                                                         |
| .     |           |                               |                                                         |
| .     |           |                               |                                                         |
| .     |           |                               |                                                         |
| 904   | `0x500f`  | Valve reports: 10             |                                                         |
| 926   | `0x500e`  | **End time**: 1752416907      | 1752416907 (2025-07-13 04:48:27 UTC)                    |
|       | `0x5010`  | Valve reports: 0              | [different for earlier minimum 0.1 m3 flow]             |
