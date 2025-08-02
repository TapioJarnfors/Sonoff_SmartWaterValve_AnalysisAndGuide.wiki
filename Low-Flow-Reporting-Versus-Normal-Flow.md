> **zen2** [yesterday]  
> Hi All,
>
> Thank you for your interest! I’ve documented my reverse-engineering process for the SONOFF Smart Water Valve’s custom Zigbee attributes using Zigbee2MQTT and Wireshark. My watering system uses low flow volumes, which was the main reason to investigate and study how the valve operates in an "out of normal" range. The flow range of the SONOFF Smart Water Valve starts from 0.1 m³/h, while my system uses around 0.07 m³/h. The valve works with timed irrigation as needed, but its reporting differs compared to the "normal flow range."
>
> 🔍 Repository: SONOFF Smart Water Valve Attribute Analysis  
> 📄 Technical Deep Dive: See the analysis in Sonoff_SmartWaterValveAnalysis_0r0.md
>
> *"Really good analysis that is really interesting for me as I don't let enough water goes to be able to get a flow value.
Based on your analysis do you think it's possible to expose two accumulated counter in liters unit: one for the current cycle and a global one ?"*

> **TapioJarnfors** [9 hours ago]  
> Based on the information I have found, the short answer is “No” for reporting low flow values. A longer comment is that I have not found a way to obtain flow values below 0.1 m³/h. I think it is technically possible to get even lower flow values, but for some reason, the values start from 0.1 m³/h :(
> 
> *"I think it is technically possible to get even lower flow values, but for some reason, the values start from 0.1 m³/h :("*


<img width="1280" height="720" alt="20250802_LowFlowReportingVersusNormalFlow" src="https://github.com/user-attachments/assets/3e75eef2-11cc-4e39-808b-6a74ba403720" />
