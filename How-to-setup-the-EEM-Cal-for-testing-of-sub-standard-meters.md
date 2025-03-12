Here’s an improved and polished version of the document with better grammar, clarity, and formatting:

---

# How to Set Up the EEM Cal for Testing Substandard Meters

## Launching the Main Program

Open the startup application, **YConquer.exe**, located in the installation directory.

---

## System Settings

To access the system settings menu, follow this navigation path:  
**[Software Systems Management] → [Meter Test System Setup...]**

Refer to the screenshot below for guidance:  
![system setup](https://github.com/user-attachments/assets/c6f67d8e-cca7-412c-b201-70927f3fc119)

---

## Basic Information Setup

When configuring the system, ensure the following details are addressed:

1. Confirm if the **Power Source** is included.  
2. Verify if the **Error Calculation System** is included.  
3. Check if the **Reference Standard Meter** is included.  
4. Ignore other options unless necessary.  
5. Set the **System Serial Number** and the **Maximum Number of Meters Under Test at a Time**.

Refer to the image below for further clarification:  
![image-20241031212441898](https://github.com/user-attachments/assets/93479cff-ab81-44b5-bee2-f71919999f0e)

---

## Power Source Settings

Please configure the power source information as outlined below:

1. **Type of Power Source:** Three-phase source.  
2. **Version Number:** New System 8.0.  
3. **Serial COM Port:** Set to the PC's actual serial port connected to the test bench.  

Refer to the screenshot below for guidance:  
   ![image-20241031215025007](https://github.com/user-attachments/assets/687459ee-95cf-44c5-a8bd-f5fca3428fba)

---

## Error Calculation System Settings

1. **Counter Version:** D-Type Error Counter.  
2. **Channel Settings:** Retain the default settings. Adjust only if using multiple scanning heads.  

See the example below for reference:  
   ![image-20241103181009475](https://github.com/user-attachments/assets/656b4f42-b22f-4618-8c2c-4f40ee5732f9)

---

## Reference Standard Meter Settings

When configuring the reference standard meter, follow these steps:

1. Select the appropriate **Reference Standard Meter** (e.g., **K8**).  
2. Enter the **Maximum Voltage (V):** 480.  
3. Enter the **Maximum Current (A):** 160.  
4. Set the **Impulse Constant** for the standard meter. Use the default value if employing **K8F**.  
5. Select the **Accuracy of the Reference Standard Meter:** 0.02%.  
6. Choose the **Reference Standard Meter Type:**  
   - Multi-Constant Standard Meter via PC.  
   - Three-phase.  
7. Configure a **Dedicated Serial Port** to connect with the reference standard meter.  
8. Set the **Standard Pulse:** Maintain the default setting or a standard pulse count that meets the required threshold.  

Refer to the image below for additional guidance:  
   ![image-20241103195449172](https://github.com/user-attachments/assets/009bfc73-9edc-479e-9242-a51b0ca6deb6)

---