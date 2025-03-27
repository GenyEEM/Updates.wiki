## 1. **Introduction**

The **Geny EEM PC Software** is a proprietary software suite designed exclusively for GENY test benches. It includes a series of toolkit programs and a collection of procedures for performing **sequency tests**. The software is developed to run on Windows-based systems and is fully compatible with Windows 11 or later versions.

Among the tools provided by the Geny EEM software, the **toolkit program** plays a critical role in automating specific test functionalities, such as the **Dial Test** and the **Basic Error Test**. These functionalities are essential for ensuring the accuracy and reliability of test bench operations. By leveraging Geny EEM's dynamic library, `ctrcomm.dll`, the toolkit program communicates with the test bench via a serial port, enabling precise control and data exchange during testing.

This article will provide an in-depth look at the toolkit program, its integration with the Geny EEM software, and how it uses `ctrcomm.dll` to perform these two key functionalities. Additionally, we will capture and analyze serial port communication data, which will serve as a reference for documenting the communication protocol.

## 2. **Toolkit Program Overview**

The **toolkit program** is a versatile tool within the Geny EEM software suite, designed to provide a wide range of functionalities for interacting with Geny test benches. It enables users to perform various tasks efficiently, including:

1. **Test Bench Communication Testing**  
   Ensures proper communication between the PC and the test bench via the serial port.

2. **Power Source Control**  
   Provides control over the power source used in testing.

3. **Power Source Fine-Tuning**  
   Allows for precise adjustments to the power source settings.

4. **Error Calculation System for Pulsing Tests**  
   Facilitates the calculation of errors during pulsing tests.

![image](https://github.com/user-attachments/assets/62b2c38f-05e1-4280-a702-723f167e7a4e)

Other advanced functionalities include:  
- **Advanced Power Source Debugging**  
  Tools for in-depth debugging of power source behavior.  
- **Meter Readout**  
  Reading data directly from the meter under test.  
- **Radian Toolkit**  
  Additional tools for specific testing scenarios.

![image](https://github.com/user-attachments/assets/a3c06e5e-6ba8-4f0c-84f0-e9dbe8402887)

The program organizes these functionalities into grouped pages using intuitive page controls. This structured design makes it easy for users to navigate and manage different tools within the program.

The functionalities related to **Dial Test** and **Basic Error Test** are located within the **Error Calculation System** page. These features are crucial for evaluating the performance and accuracy of the test bench during specific testing scenarios.


## 3. **Implementation Details**

The **toolkit program** utilizes the dynamic library `ctrcomm.dll` to interact with the test bench through the serial port and execute the functionalities of **Dial Test** and **Basic Error Test**. Below are the key steps involved in using the toolkit to perform these tests:

### **Step 1: Initialize the Toolkit Program**
- Launch the **Geny EEM PC Software** and open the **Toolkit Program**.
- Navigate to the **Error Calculation System** page, where the functionalities for **Dial Test** and **Basic Error Test** are located. 
Please refer to the software snapshot below.

### **Step 2: Establish Serial Port Communication**
- The toolkit program uses `ctrcomm.dll` to establish communication with the test bench via a serial port. 
- Ensure the correct COM port is selected, and verify the connection by performing a **Communication Test** from the toolkit.
Please refer to the software snapshot below.

![image](https://github.com/user-attachments/assets/eaa43f34-fd06-4719-9cd4-704fc5d6d1e1)

### **Step 3: Configure Test Parameters**
- For **Dial Test**:

  * Input the required parameters, such as test duration, dial range(dosage), or expected values.
  * Select the appropriate power source settings to simulate the test conditions.
  Note: Ensure that the option for pulsing error is selected if it is needed.  Please refer to the software snapshot below.

![image](https://github.com/user-attachments/assets/99796de4-1e3e-4e39-a1c8-0c1b8a5fbb46)

- For **Basic Error Test**:

    - Define the error calculation parameters, including the pulse count and test duration.
   
![image](https://github.com/user-attachments/assets/d8072ff2-e49b-469a-a33d-1032ba7eb093)

for error calculator in which 
* the term `sampling pulse(s)` refers to the number of pulses detected and measured by the meter's LED.
* The term `DUT constant` denotes the electricity meter constant measured in kilowatt-hours (kWh).
* The term `RSM constant` refers to the current constants of the standard meter.
* The term `DUT position` refers to the address of the meter's position used for RS485 communication.
* `DUT input chn` refers to the LED pulse pathway directed towards the error calculator.

    - Choose the measurement mode (e.g., energy or power) based on the test requirements.

 ![image](https://github.com/user-attachments/assets/1f909335-3295-4b85-a8b7-9bf146da5f42)





### **Step 4: Execute the Test**
- Start the **Dial Test** or **Basic Error Test** from the corresponding section in the **Error Calculation System** page.
- The toolkit program sends commands to the test bench via the serial port, controlling the power source and monitoring the test progress.

![image](https://github.com/user-attachments/assets/59f278c4-6f7f-4ab4-b794-cdcc4cf8f7ad)

### **Step 5: Monitor and Log Results**
- During the test, the program continuously communicates with the test bench to:
  - Display the accumulated impulses, power accumulation, and mean power from the reference standard meter in real-time (for Dial Test).
  - Press the `Read Err%` button to display errors in the log area. (for Basic Error Test).
- The results are displayed in real-time and can be logged for further analysis.


Here is the **Implementation of Source Code** section in English, demonstrating how to implement the **Dial Test** and **Basic Error Test** functionalities using Delphi. The sample program serves as a reference for customers.

---

## **4. Implementation of Source Code**

### **Overview**
The toolkit program, written in Delphi, uses the dynamic library `ctrcomm.dll` to establish serial communication with the test bench and implement the **Dial Test** and **Basic Error Test** functionalities. Below are the main steps and key logic for the implementation.

Note: The `ctrcomm.dll` is an **ActiveX DLL**, which means it needs to be registered on the system before it can be used in your Delphi application. Below is an explanation of how to register and use an ActiveX DLL.

---

### **Dial Test Implementation**
The Dial Test is a process designed to verify the accuracy of an energy meter by simulating real-world conditions. Below is the detailed program flow for implementing the Dial Test:

#### **Program Logic**
1. **Load the Dynamic Library ctrcomm.dll**
   Create an instance of the COM object and call its methods. For example:

```
...
geny_api: YCIVCtrClass;
...
geny_api := CoYCIVCtrClass.Create;
...

```

2. **Set Power Parameters and Start Power Output**  
   - Configure the power source parameters, such as voltage, current, and power factor.  
   - Once the parameters are set, start the power source to output the required power to the energy meter under test.

3. **Set Dial Test Parameters and Send Commands**  
   - Define the parameters for the Dial Test, including the dosage (e.g., energy to be consumed) or the duration of the test.  
   - When the parameters are ready, send the commands and parameters to the error calculator (via the communication interface).

```
procedure TForm1.SetupDailTest(portId, ImpValue, AccessNbr, Mode: integer);
var
  ws : WideString;
begin
  ws := geny_api.ErrCounterZouZi(portId, geny_comm_setting, 199, ImpValue, AccessNbr , Mode);
  if SameText(reply_geny, ws) then
    RzMemo1.Lines.add(format('Dail test starts->%s', [ws]))
  else
    RzMemo1.Lines.add(format('Dail test fail->%s', [ws]));
end;
```

4. **Read Data from the Error Calculator**  
   - Continuously read and display the current cumulative energy from the error calculator during the test.  
   - This allows real-time monitoring of the energy being measured by the meter.

5. **Stop the Test and Retrieve Pulsing Test Error**  
   - Once the specified energy dosage or time is reached, stop the test.  
   - Retrieve the pulsing test error value from the error calculator and display it as the final result.

6. **Verify Results**  
   Compare the dial values with the expected values and output the test results.

