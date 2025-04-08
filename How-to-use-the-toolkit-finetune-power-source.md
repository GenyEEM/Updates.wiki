
![image](https://user-images.githubusercontent.com/63786801/233791604-72c1bef0-e73f-4aa5-9438-da86cb9a472a.png)

---

1. Set the power source output to **220V 5A three-phase** at the power source control interface **○8**.  
2. First, click **Read Reference (○5)** to ensure proper communication with the standard meter. The reading will be displayed in area **○7**.  
3. Select the phase: **A, B, or C (○1)**.  
4. Then, choose the voltage mode:  
   - **Voltage C (○2)** represents the electrical meter.  
   - **Voltage L (○2)** represents the mechanical meter.  
5. If the current needs adjustment, select **Current** to make changes under **○3**.  
6. If the phase position needs adjustment, select **Phase C (○3)** or **Phase L (○3)**:  
   - **Phase C** represents the phase of the electrical meter.  
   - **Phase L** represents the phase of the mechanical meter.  
7. In area **○6**, input the following values into the chart:  
   - Under “U, C,” input **1**.  
   - Under “I,” input **1**.  
   - Under “Phpos.C,” input **1**.  
   **Why input 1?** Because the VFD preset fine-tuning range is **0.95~1.05**. Before fine-tuning, the toolkit does not have the exact value from the 158 board, so the default preset value is **1**.  
8. Click **Adjust Select Phase (○4)**.  
9. Wait for the adjustment to finish (approximately **15 seconds**) and then click **○5** to view the result.

---