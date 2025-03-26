## 1. **Introduction**

The **Geny EEM PC Software** is a proprietary software suite designed exclusively for GENY test benches. It includes a series of toolkit programs and a collection of procedures for performing **sequency tests**. The software is developed to run on Windows-based systems and is fully compatible with Windows 11 or later versions.

Among the tools provided by the Geny EEM software, the **toolkit program** plays a critical role in automating specific test functionalities, such as the **Dial Test** and the **Basic Error Test**. These functionalities are essential for ensuring the accuracy and reliability of test bench operations. By leveraging Geny EEM's dynamic library, `ctrcomm.dll`, the toolkit program communicates with the test bench via a serial port, enabling precise control and data exchange during testing.

This article will provide an in-depth look at the toolkit program, its integration with the Geny EEM software, and how it uses `ctrcomm.dll` to perform these two key functionalities. Additionally, we will capture and analyze serial port communication data, which will serve as a reference for documenting the communication protocol.
