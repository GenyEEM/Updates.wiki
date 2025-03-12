
![image](https://user-images.githubusercontent.com/63786801/233791604-72c1bef0-e73f-4aa5-9438-da86cb9a472a.png)


1. Control the source output to **220V 5A three-phase** at the power source control interface **○8**.  
2. First, click **Read Reference (○5)** to ensure that the standard meter communication is functioning properly. The reading will display in area **○7**.  
3. Select the phase: **A, B, or C (○1)**.  
4. Then, select the voltage mode:  
   - **Voltage C (○2)** represents the electrical meter.  
   - **Voltage L (○2)** represents the mechanical meter.  
5. If you need to adjust the current, select **Current** to make adjustments below **○3**.  
6. If you need to adjust the phase position, select **Phase C (○3)** or **Phase L (○3)**:  
   - **Phase C** represents the electrical meter phase.  
   - **Phase L** represents the mechanical meter phase.  
7. In area **○6**, input the following values into the chart:  
   - Below “U, C,” input **1**.  
   - Below “I,” input **1**.  
   - Below “Phpos.C,” input **1**.  
   **Why do we need to input 1?** Because the VFD preset fine-tune range is **0.95~1.05**. Before fine-tuning, the toolkit does not know the exact value on the 158 board, so it is preset to the default value of **1**.  
8. Click **Adjust Select Phase (○4)**.  
9. Wait for the adjustment to complete (approximately **15 seconds**) and then click **○5** to view the result.


