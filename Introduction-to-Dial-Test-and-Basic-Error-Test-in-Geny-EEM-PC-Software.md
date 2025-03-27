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
