#### Event Timeline for Timed Irrigation less than 0.1 m³/h (Mapped to Packet Captures)

_Summary: This final event timeline covers a test with a broken pipe and minimal flow, illustrating how the system handles edge cases and incomplete data. It is valuable for understanding system robustness and error handling._

Wireshark captures show the following sequence of events for a timed irrigation cycle, confirming the system's operation as per the CSV-defined parameters:
Wireshark file name: `20250713_TimedCapture_080706_0.0Flow_1.pcapng` (pipe was broken during capture, so only partial data were available and thus we make a new capture with 0.0 flow rate as 20250713_TimedCapture_080706_0.0Flow_1.pcapng)
Parameters for this capture:

- **Flow Rate**: 0.0 m³/h
- **Number of individual cycles**: 8 times
- **Time for irrigation as Valve OPEN**: 7 seconds
- **Time between cycles**: 6 seconds

After the pipe was broken, the attribute 0x500f was incremented and was 32 at the end of the capture. File name is 20250713_TimedCapture_080706_0.0Flow_1.pcapng and frame number 1629.

Idea of this test is to have a small flow of water but there is now flow volume shown in user interface.

| Frame | Attribute | Event                         | Critical Observations                                   |
| ----- | --------- | ----------------------------- | ------------------------------------------------------- |
| 7     | `0x5008`  | **Write to valve**: 8 / 7 / 6 | {0xa, 0x0, 0x8, 0x0, 0x0, 0x0, 0x7, 0x0, 0x0, 0x0, 0x6} |
| 17    | `0x5009`  | Valve reports empty string    | {0xa, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0} |
| 19    | `0x5008`  | Valve reports as configured   | {0xa, 0x1, 0x8, 0x0, 0x0, 0x0, 0x7, 0x0, 0x0, 0x0, 0x6} |
| 21    | `0x0000`  | **Valve OPENED**              | Irrigation start trigger                                |
| 23    | `0x500d`  | **Start time**: 1752421894    | 2025-07-13 06:04:54 UTC                                 |
|       | `0x5010`  | Valve reports: 0              |                                                         |
| 76    | `0x5006`  | Valve reports: 8              |                                                         |
|       | `0x5007`  | Valve reports: 0              |                                                         |
| 78    | `0x0000`  | **Valve CLOSED**              | Irrigation stop                                         |
| 80    | `0x500e`  | **End time**: 1752421901      | 2025-07-13 06:05:01 UTC                                 |
| 131   | `0x5008`  | Valve reports: 8 / 7 and 6    | and second cycle as 0x2                                 |
|       |           |                               | {0xa, 0x2, 0x8, 0x0, 0x0, 0x0, 0x7, 0x0, 0x0, 0x0, 0x6} |
| 133   | `0x0000`  | **Valve OPENED**              | Irrigation start trigger                                |
| 135   | `0x500d`  | **Start time**: 1752421907    | 2025-07-13 06:05:07 UTC                                 |
| 192   | `0x5006`  | Valve reports: 8              |                                                         |
|       | `0x5007`  | Valve reports: 0              |                                                         |
| 194   | `0x0000`  | **Valve CLOSED**              | Irrigation stop                                         |
| 196   | `0x500e`  | **End time**: 1752421914      | 2025-07-13 06:05:14 UTC                                 |
| 248   | `0x5008`  | Valve reports: 8 / 7 and 6    | and third cycle as 0x3                                  |
|       |           |                               | {0xa, 0x3, 0x8, 0x0, 0x0, 0x0, 0x7, 0x0, 0x0, 0x0, 0x6} |
| 250   | `0x0000`  | **Valve OPENED**              | Irrigation start trigger                                |
| 252   | `0x500d`  | **Start time**: 1752421920    | 2025-07-13 06:05:20 UTC                                 |
| 291   | `0x5006`  | Valve reports: 8              |                                                         |
|       | `0x5007`  | Valve reports: 0              |                                                         |
| .     |           |                               |                                                         |
| 711   | `0x0000`  | **Valve CLOSED**              | Irrigation stop                                         |
| 713   | `0x500e`  | **End time**: 1752421993      | 2025-07-13 06:06:33 UTC                                 |
| 1251  | `0x500f`  | Valve reports: 32             |                                                         |

