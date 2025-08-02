### Event Timeline for Quantitative Irrigation less than 0.1 m³/h (Mapped to Packet Captures)

_Summary: This section details the event sequence for a quantitative irrigation cycle at very low flow rates, highlighting how the system responds and which attributes are affected. It is useful for understanding system behavior under minimal flow conditions._

Wireshark captures show the following sequence of events for a quantitative irrigation cycle, confirming the system's operation as per the defined attributes:
Wireshark file name: `20250713_QuantitativeCapture_041115_0.0Flow.pcapng`
Parameters for this capture:

- **Flow Rate**: 0.0 m³/h
- **Number of individual cycles**: 4 times
- **Volume for irrigation as Valve OPEN**: 11 liters
- **Time between cycles**: 15 seconds

| Frame | Attribute | Event                                    | Critical Observations                                   |
| ----- | --------- | ---------------------------------------- | ------------------------------------------------------- |
| 6     | `0x5009`  | **Write to valve**:4 / 11 / 15           | {0xa, 0x0, 0x4, 0x0, 0x0, 0x0, 0xb, 0x0, 0x0, 0x0, 0xf} |
| 12    | `0x5008`  | Valve reports empty string               | {0xa, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0} |
| 14    | `0x5009`  | Valve reports as configured              | {0xa, 0x1, 0x4, 0x0, 0x0, 0x0, 0xb, 0x0, 0x0, 0x0, 0xf} |
| 16    | `0x0000`  | **Valve OPENED**                         | Irrigation start trigger                                |
| 26    | `0x5007`  | Valve reports: 0                         |                                                         |
|       | `0x500d`  | **Start time**: 1752389501               | 2025-07-13 04:11:41 UTC                                 |
|       | `0x5010`  | Valve reports: 1                         |                                                         |
| 97    | `0x500c`  | Valve reports: 1                         |                                                         |
| 99    | `0x500c`  | Valve reports: 1                         |                                                         |
| 121   | `0x500c`  | Valve reports: 1                         |                                                         |
| 137   | `0x500c`  | Valve reports: 1                         |                                                         |
| 179   | `0x5006`  | Valve reports: 60 (60 seconds elapsed)   |                                                         |
| 266   | `0x5006`  | Valve reports: 120 (120 seconds elapsed) |                                                         |
| 350   | `0x5006`  | Valve reports: 180 (180 seconds elapsed) |                                                         |

... (continues with similar pattern) ...
Manually closed the valve and data capturing of the irrigation cycle

### Event Timeline for Quantitative Irrigation 0.6 m³/h (Mapped to Packet Captures)

_Summary: This section shows the event timeline for a quantitative irrigation cycle at a higher flow rate (0.6 m³/h), allowing comparison with lower flow scenarios and helping to identify any differences in attribute reporting or system response._

Wireshark captures show the following sequence of events for a quantitative irrigation cycle, confirming the system's operation as per the defined attributes:
Wireshark file name: `20250713_QuantitativeCapture_041115_0.6Flow.pcapng`
Parameters for this capture:

- **Flow Rate**: 0.6 m³/h
- **Number of individual cycles**: 4 times
- **Volume for irrigation as Valve OPEN**: 11 liters
- **Time between cycles**: 15 seconds

| Frame | Attribute | Event                          | Critical Observations                                   |
| ----- | --------- | ------------------------------ | ------------------------------------------------------- |
| 5     | `0x5009`  | **Write to valve**:4 / 11 / 15 | {0xa, 0x0, 0x4, 0x0, 0x0, 0x0, 0xb, 0x0, 0x0, 0x0, 0xf} |
| 13    | `0x5009`  | Valve reports as configured    | {0xa, 0x1, 0x4, 0x0, 0x0, 0x0, 0xb, 0x0, 0x0, 0x0, 0xf} |
| 15    | `0x0000`  | **Valve OPENED**               | Irrigation start trigger                                |
| 17    | `0x5007`  | Valve reports: 0               | 0 liters                                                |
|       | `0x500d`  | **Start time**: 1752425119     | 2025-07-13 05:05:19 UTC                                 |
|       | `0x5010`  | Valve reports: 1               | Normal operation                                        |
| 63    | `0x0000`  | Flow: 0.6 m³/h (1)             | Current flow rate                                       |
| 79    | `0x500f`  | Valve reports: 35              | 35 liters                                               |
| 95    | `0x5007`  | Valve reports: 1               | 1 liter                                                 |
| 115   | `0x500f`  | Valve reports: 36              | 36 liters                                               |
| 132   | `0x5007`  | Valve reports: 2               | 2 liters                                                |
| 150   | `0x500f`  | Valve reports: 37              | 37 liters                                               |
| 166   | `0x5007`  | Valve reports: 3               | 3 liters                                                |
| 184   | `0x500f`  | Valve reports: 38              | 38 liters                                               |
| 200   | `0x5007`  | Valve reports: 4               | 4 liters                                                |
| 220   | `0x500f`  | Valve reports: 39              | 39 liters                                               |
| 236   | `0x5007`  | Valve reports: 5               | 5 liters                                                |
| 254   | `0x500f`  | Valve reports: 40              | 40 liters                                               |
| 270   | `0x5007`  | Valve reports: 6               | 6 liters                                                |
| 288   | `0x500f`  | Valve reports: 41              | 41 liters                                               |
| 304   | `0x5007`  | Valve reports: 7               | 7 liters                                                |
| 323   | `0x500f`  | Valve reports: 42              | 42 liters                                               |
| 341   | `0x5007`  | Valve reports: 8               | 8 liters                                                |
| 357   | `0x500f`  | Valve reports: 43              | 43 liters                                               |
| 378   | `0x5007`  | Valve reports: 9               | 9 liters                                                |
| 395   | `0x500f`  | Valve reports: 44              | 44 liters                                               |
| 411   | `0x5006`  | Valve reports: 60              | 60 liters                                               |
| 427   | `0x5007`  | Valve reports: 10              | 10 liters                                               |
| 443   | `0x500f`  | Valve reports: 45              | 45 liters                                               |
| 462   | `0x5007`  | Valve reports: 11              | 11 liters                                               |
| 474   | `0x5006`  | Valve reports: 68              | 68 liters                                               |
|       | `0x5007`  | Valve reports: 11              | 11 liters                                               |
| 476   | `0x0000`  | **Valve CLOSED**               | Irrigation stop                                         |
| 478   | `0x500e`  | **End time**: 1752425187       | 2025-07-13 05:06:27 UTC                                 |
| 480   |           | Valve reports: Too low Flow    | Indication of successful closed state?                  |
| 537   | `0x5009`  | **Write to valve**:4 / 11 / 15 | {0xa, 0x2, 0x4, 0x0, 0x0, 0x0, 0xb, 0x0, 0x0, 0x0, 0xf} |
| 539   | `0x0000`  | **Valve OPENED**               | Irrigation start trigger                                |
| 541   | `0x5006`  | Valve reports: 0               |                                                         |
|       | `0x5007`  | Valve reports: 0               |                                                         |
|       | `0x500d`  | **Start time**: 1752425202     | 2025-07-13 05:06:42 UTC                                 |
| 575   | `0x0000`  | Flow: 0.6 m³/h (1)             | Current flow rate                                       |
| 577   | `0x500f`  | Valve reports: 46              |                                                         |
| 604   | `0x5007`  | Valve reports: 1               |                                                         |
| 620   | `0x500f`  | Valve reports: 47              |                                                         |
| 639   | `0x5007`  | Valve reports: 2               |                                                         |
| 655   | `0x500f`  | Valve reports: 48              |                                                         |
| 674   | `0x5007`  | Valve reports: 3               |                                                         |
| 690   | `0x500f`  | Valve reports: 49              |                                                         |
| 674   | `0x5007`  | Valve reports: 4               |                                                         |
| .     |           |                                |                                                         |
| .     |           |                                |                                                         |
| .     |           |                                |                                                         |
| 1797  | `0x5007`  | Valve reports: 11              |                                                         |
|       | `0x500f`  | Valve reports: 79              |                                                         |
| 1809  | `0x5006`  | Valve reports: 68              |                                                         |
|       | `0x5007`  | Valve reports: 11              |                                                         |
| 1811  | `0x0000`  | **Valve CLOSED**               | Irrigation stop                                         |
| 1813  | `0x500e`  | **End time**: 1752425431       | 2025-07-13 05:10:31 UTC                                 |
|       | `0x5010`  | Valve reports: 0               |                                                         |
| 2640  | `0x500f`  | Valve reports 79               |                                                         |
