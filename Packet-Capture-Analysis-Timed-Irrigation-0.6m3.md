### Event Timeline for Timed Irrigation 0.6 m³/h (Mapped to Packet Captures)

_Summary: This section repeats the timed irrigation test at 0.6 m³/h, providing another data point for comparison and confirming the consistency of attribute reporting across different flow rates._

Parameters for this capture are same except the flow is 0.6 Wireshark captures show the following sequence of events for a timed irrigation cycle:
Wireshark file name: `20250713_TimedCapture_080706_0.6Flow.pcapng`

Parameters for this capture:

- **Flow Rate**: 0.6 m³/h
- **Number of individual cycles**: 8 times
- **Time for irrigation as Valve OPEN**: 7 seconds
- **Time between cycles**: 6 seconds
  Idea is to compare the 0.3 and 0.6 flow rates to see if there are any differences in behavior.

| Frame | Attribute | Event                         | Critical Observations                                   |
| ----- | --------- | ----------------------------- | ------------------------------------------------------- |
| 8     | `0x5008`  | **Write to valve**: 8 / 7 / 6 | {0xa, 0x0, 0x8, 0x0, 0x0, 0x0, 0x7, 0x0, 0x0, 0x0, 0x6} |
| 14    | `0x5009`  | Valve reports empty string    | {0xa, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0} |
| 16    | `0x5008`  | Valve reports as configured   | {0xa, 0x1, 0x8, 0x0, 0x0, 0x0, 0x7, 0x0, 0x0, 0x0, 0x6} |
| 18    | `0x0000`  | **Valve OPENED**              | Irrigation start trigger                                |
| 20    | `0x5007`  | Valve reports: 0              |                                                         |
|       | `0x500d`  | **Start time**: 1752419049    | 2025-07-13 05:17:29 UTC                                 |
|       | `0x5010`  | Valve reports: 1              | [different for earlier 0.1 m3 / h flow]                 |
| 66    | `0x0000`  | Flow: 0.6 m³/h (6)            | Current flow                                            |
| 68    | `0x500f`  | Valve reports: 16             |                                                         |
| 96    | `0x5007`  | Valve reports: 1              |                                                         |
| 106   | `0x5006`  | Valve reports: 8              |                                                         |
|       | `0x5007`  | Valve reports: 1              |                                                         |
| 108   | `0x0000`  | **Valve CLOSED**              | Irrigation stop                                         |
| 110   | `0x500e`  | **End time**: 1752419056      | 2025-07-13 05:17:36 UTC                                 |
| 136   |           | Valve reports: Too low Flow   | Indication of successful closed state?                  |
| 161   | `0x5008`  | Valve reports: 8 / 7 and 6    | and second cycle as 0x2                                 |
|       |           |                               | {0xa, 0x2, 0x8, 0x0, 0x0, 0x0, 0x7, 0x0, 0x0, 0x0, 0x6} |
| 163   | `0x0000`  | **Valve OPENED**              | Irrigation start trigger                                |
| 165   | `0x500d`  | **Start time**: 1752419062    | 2025-07-13 05:17:42 UTC                                 |
|       | `0x5007`  | Valve reports: 0              |                                                         |
| 199   | `0x0000`  | Flow: 0.6 m³/h (6)            | Current flow                                            |
| 201   | `0x500f`  | Valve reports: 17             |                                                         |
| 227   | `0x5007`  | Valve reports: 1              |                                                         |
| 237   | `0x5006`  | Valve reports: 8              |                                                         |
|       | `0x5007`  | Valve reports: 1              |                                                         |
| 238   | `0x0000`  | **Valve CLOSED**              | Irrigation stop                                         |
| 241   | `0x500e`  | **End time**: 1752419069      | 2025-07-13 05:17:49 UTC                                 |
| 267   |           | Valve reports: Too low Flow   | Indication of successful closed state?                  |
| 291   | `0x5008`  | Valve reports: 8 / 7 and 6    | and third cycle as 0x3                                  |
|       |           |                               | {0xa, 0x3, 0x8, 0x0, 0x0, 0x0, 0x7, 0x0, 0x0, 0x0, 0x6} |
| 293   | `0x0000`  | **Valve OPENED**              | Irrigation start trigger                                |
| 295   | `0x5007`  | Valve reports: 0              |                                                         |
|       | `0x500d`  | **Start time**: 1752419075    | 2025-07-13 05:17:55 UTC                                 |
| 330   | `0x0000`  | Flow: 0.6 m³/h (6)            | Current flow                                            |
| 332   | `0x500f`  | Valve reports: 18             |                                                         |
| 338   | `0x5006`  | Valve reports: 8              |                                                         |
| .     |           |                               |                                                         |
| 358   | `0x5007`  | Valve reports: 1              |                                                         |
| .     |           |                               |                                                         |
| 446   | `0x500f`  | Valve reports: 19             |                                                         |
| .     |           |                               |                                                         |
| 597   | `0x500f`  | Valve reports: 20             |                                                         |
| .     |           |                               |                                                         |
| 728   | `0x500f`  | Valve reports: 21             |                                                         |
| .     |           |                               |                                                         |
| 854   | `0x500f`  | Valve reports: 22             |                                                         |
| .     |           |                               |                                                         |
| 985   | `0x500f`  | Valve reports: 23             |                                                         |
| .     |           |                               |                                                         |
| 1029  | `0x500e`  | **End time**: 1752419148      | 2025-07-13 05:19:08 UTC                                 |
|       | `0x5010`  | Valve reports: 0              | [different for earlier minimum 0.1 m3 flow]             |
| 1055  |           | Valve reports: Too low Flow   | Indication of successful closed state?                  |
