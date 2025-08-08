1. **Attribute Behavior at Low Flow**:

   - During very low or zero flow conditions, attributes such as `0x500f`, `0x5006`, and `0x5008` may not increment or report as consistently as they do during high flow. This is likely due to internal logic or sensor thresholds in the valve firmware. For example, `0x500f` may increment more slowly or stall, and `0x5006` may not reflect elapsed time as precisely. This should be considered when analyzing or troubleshooting irregular irrigation events.

2. **Structure of Timed or Quantitative Configuration Attributes**

   The attributes `0x5008` and `0x5009` are used to configure the irrigation cycles, with `0x5008` for timed irrigation and `0x5009` for quantitative irrigation. The structure of these attributes is consistent across different flow rates, but the values change based on the configuration set by the user.

   #### Byte Map for 0x5008 (Timed Irrigation)

   ```markdown
   | Byte    | 0    | 1    | 2      | 3    | 4-6            | 7    | 8-10           |
   | ------- | ---- | ---- | ------ | ---- | -------------- | ---- | -------------- |
   | Desc    | Len  | Ctrl | Cycles | N/A  | Duration (s)   | N/A  | Interval (s)   |
   | Example | 0x0a | 0x00 | 0x08   | 0x00 | 0x00 0x00 0x07 | 0x00 | 0x00 0x00 0x06 |
   ```

   **Detailed Structure:**

   - **Byte 0:** Length of the data field (0x0a)
   - **Byte 1:** Control flag (0x00 or 0x01)
   - **Byte 2:** Total irrigation cycles
   - **Byte 3:** Not in use
   - **Bytes 4-6:** Single irrigation duration (in seconds)
   - **Byte 7:** Not in use
   - **Bytes 8-10:** Time interval between two adjacent irrigations (in seconds)

   #### Byte Map for 0x5009 (Quantitative Irrigation)

   ```markdown
   | Byte    | 0    | 1    | 2      | 3    | 4-6            | 7    | 8-10           |
   | ------- | ---- | ---- | ------ | ---- | -------------- | ---- | -------------- |
   | Desc    | Len  | Ctrl | Cycles | N/A  | Volume (L)     | N/A  | Interval (s)   |
   | Example | 0x0a | 0x00 | 0x64   | 0x00 | 0x00 0x19 0x64 | 0x00 | 0x01 0x51 0x80 |
   ```

   **Detailed Structure:**

   - **Byte 0:** Length of the data field (0x0a)
   - **Byte 1:** Control flag (0x00 or 0x01)
   - **Byte 2:** Total irrigation cycles
   - **Byte 3:** Not in use
   - **Bytes 4-6:** Single irrigation volume (in liters)
   - **Byte 7:** Not in use
   - **Bytes 8-10:** Time interval between two adjacent irrigations (in seconds)

3. **Attributes in Detail**

   This section describes the main attributes and their roles in both quantitative and timed irrigation modes. Understanding these will help you interpret the event tables and packet captures.

   - **`0x0000` – Valve Status:** Indicates the current state of the valve, where **`1`** means open and **`0`** means closed. Critical for managing irrigation cycles.
   - **`0x5006` – Cycle Volume Counter / Cycle Length:** In quantitative mode, increments with each cycle to show dispensed volume. In timed mode, only provides the duration at cycle end.
   - **`0x5007` – Accumulated Water Volume:** Tracks total water dispensed in quantitative mode. In timed mode, its meaning is unclear and may require further investigation.
   - **`0x5008` / `0x5009` – Configuration Strings:** Written to the valve to set up new irrigation schedules. `0x5008` is for timed, `0x5009` for quantitative. They act as configuration commands and state echoes.
   - **`0x500d` / `0x500e` – Start/End Time:** Unix timestamps for the start and end of each irrigation cycle.
   - **`0x500f` – Cumulative Flow Counter:** Increments steadily during irrigation, tracking total flow over time.
   - **`0x5011` – Auto close when water shortage:** Automatically shut down the water valve after the water shortage exceeds 30 minutes. Requires firmware version 1.0.4 or later!


---