YC series Test Bench & YCS series Power Source Communication Protocol (Ver. 1.1)

**Content**

1. Interface Form
2. Modbus RTU Serial Port Parameters
3. Code System
4. Each Byte's Bits
5. Error Detection Field
6. CRC Check
7. Control Description
   7.1. Device Communication
   7.2. Device Address
      7.2.1. Power Source
      7.2.2. Communication Board
      7.2.3. Error Calculation System
      7.2.4. Power Consumption Test System (for Single Phase Test Bench)
      7.2.5. Power Consumption Test System (for Three Phase Test Bench)
8. Power Source Instruction Code Table
   8.1. Three-Phase Broadcast Instructions
   8.2. Single-Step Instructions
9. Communication Board Instruction Code Table
10. Error Calculator Instruction Code Table
    10.1. Broadcast Instructions
    10.2. Single-Step Instructions
11. Power Consumption Meter Instruction Code Table

**1. Interface Form**

- Hardware Interface: RS485 half-duplex
- Software Interface: Modbus RTU

**2. Modbus RTU Serial Port Parameters**

| Field          | Description                                                                 |
|----------------|-----------------------------------------------------------------------------|
| Device Address | Function Code | Data Length | Data 1 | ... | Data n | CRC High Byte | CRC Low Byte |

**3. Code System**

- 8-bit binary, hexadecimal numbers 0...9, A...F
- Each 8-bit field in the message contains two hexadecimal characters

**4. Each Byte's Bits**

- 1 start bit
- 8 data bits, with the least significant bit sent first
- 1 parity bit (if no parity is used, this bit is not present)
- 1 stop bit (if parity is used) or 2 bits (if no parity is used)

**5. Error Detection Field**

- CRC (Cyclic Redundancy Check)

**6. CRC Check**

The RTU mode includes an error detection field based on the CRC method. The CRC field checks the entire message content. The CRC field consists of two bytes, containing a 16-bit binary value. It is calculated by the transmitting device and added to the message. The receiving device recalculates the CRC of the received message and compares it with the value in the CRC field. If the values do not match, an error is detected.

The CRC process begins with a 16-bit register initialized to all "1"s. The message's consecutive 8-bit bytes are processed with the current register value. Only the 8 data bits of each character are effective for the CRC; start bits, stop bits, and parity bits are ignored.

During the CRC generation process, each 8-bit character is individually ORed with the register content. The result is shifted towards the least significant bit, with the most significant bit filled with 0. The least significant bit (LSB) is checked; if the LSB is 1, the register is ORed with a preset value. If the LSB is 0, no action is taken. This process is repeated 8 times. After the last bit (the 8th bit) is processed, the next 8-bit byte is ORed with the current register value. The final value in the register, after all bytes in the message have been processed, is the CRC value.

When adding the CRC to the message, the low byte is inserted first, followed by the high byte.

**7. Control Description**

**7.1. Device Communication**

Communication between devices and the PC is routed through the communication board for channel switching.

**7.2. Device Address**

**7.2.1. Power Source**

| Phase | Address Code |
|-------|--------------|
| A Phase | 220 |
| B Phase | 221 |
| C Phase | 222 |
| ABC Phases | 199 |

**7.2.2. Communication Board**

| Device | Address Code |
|--------|--------------|
| Communication Board | 230 |

**7.2.3. Error Calculation System**

| Error calculator | Address Code |
|-------------|--------------|
| Meter 1 | 1 |
| Meter 2 | 2 |
| Meter 3 | 3 |
| ... | ... |
| Meter N | N |

**7.2.4. Power Consumption Test System (for Single Phase Test Bench)**

| Power Consumption Meter | Address Code |
|--------------------------|--------------|
| Meter 1 Voltage Channel | 1 |
| Meter 1 Current Channel | 2 |
| Meter 2 Voltage Channel | 3 |
| Meter 4 Current Channel | 4 |
| ... | ... |
| Meter N Voltage Channel | N*2-1 |
| Meter N Current Channel | N*2 |

**7.2.5. Power Consumption Test System (for Three Phase Test Bench)**

| Power Consumption Meter | Address Code |
|--------------------------|--------------|
| Meter 1 A Phase Voltage Channel | 1 |
| Meter 1 A Phase Current Channel | 2 |
| Meter 1 B Phase Voltage Channel | 3 |
| Meter 1 B Phase Current Channel | 4 |
| Meter 1 C Phase Voltage Channel | 5 |
| Meter 1 C Phase Current Channel | 6 |
| ... | ... |
| Meter N A Phase Voltage Channel | N*6-5 |
| Meter N A Phase Current Channel | N*6-4 |
| Meter N B Phase Current Channel | N*6-3 |
| Meter N B Phase Voltage Channel | N*6-2 |
| Meter N C Phase Current Channel | N*6-1 |
| Meter N C Phase Current Channel | N*6 |

**8. Power Source Instruction Code Table**

**8.1. Three-Phase Broadcast Instructions**

| Function | Instruction Code | Parameters | Return Data |
|----------|-------------------|------------|-------------|
| Current, Voltage, Phase, Frequency Setting | 0Ah | A Phase Current (4 bytes, Float type) <br> A Phase Voltage (4 bytes, Float type) <br> A Phase Phase (4 bytes, Float type) <br> A Phase Frequency (4 bytes, Float type) <br> B Phase Current (4 bytes, Float type) <br> B Phase Voltage (4 bytes, Float type) <br> B Phase Phase (4 bytes, Float type) <br> B Phase Frequency (4 bytes, Float type) <br> C Phase Current (4 bytes, Float type) <br> C Phase Voltage (4 bytes, Float type) <br> C Phase Phase (4 bytes, Float type) <br> C Phase Frequency (4 bytes, Float type) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Phase Sequence, Mode, Inductive/Capacitive Setting | 0Bh | Phase Sequence (2 bytes, unsigned int type): 0 = Positive Phase Sequence <br> 1 = Negative Phase Sequence <br> 2 = Any Phase Sequence <br> Operating Mode (1 byte, unsigned char type): 0 = p3-4 <br> 1 = p3-2 <br> 2 = Q3-4 <br> 3 = Q3-2 <br> Inductive/Capacitive (1 byte, unsigned char type): 0 = Inductive <br> 1 = Capacitive | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Current, Voltage, Phase, Frequency Transmission | 0Ch | A Phase Current (4 bytes, Float type) <br> A Phase Voltage (4 bytes, Float type) <br> A Phase Phase (4 bytes, Float type) <br> A Phase Frequency (4 bytes, Float type) <br> B Phase Current (4 bytes, Float type) <br> B Phase Voltage (4 bytes, Float type) <br> B Phase Phase (4 bytes, Float type) <br> B Phase Frequency (4 bytes, Float type) <br> C Phase Current (4 bytes, Float type) <br> C Phase Voltage (4 bytes, Float type) <br> C Phase Phase (4 bytes, Float type) <br> C Phase Frequency (4 bytes, Float type) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| UA and UB, UA and UC Phase Setting | 0Dh | B Phase Value (4 bytes, Float type) <br> C Phase Value (4 bytes, Float type) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |

**8.2. Single-Step Instructions**

| Function | Instruction Code | Parameters | Return Data |
|----------|-------------------|------------|-------------|
| Current Output | 0AH | Current Value (4 bytes, unsigned long type, actual current value * 1000) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Voltage Output | 0BH | Voltage Value (4 bytes, unsigned long type, actual voltage value * 1000) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Phase Setting | 0CH | Phase Value (4 bytes, unsigned long type, actual phase value * 1000) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Frequency Setting | 0DH | Frequency Value (4 bytes, unsigned long type, actual frequency value * 1000) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Current, Voltage, Phase, Frequency Setting | 0EH | Current Value (4 bytes, unsigned long type, actual current value * 1000) <br> Voltage Value (4 bytes, unsigned long type, actual voltage value * 1000) <br> Phase Value (4 bytes, unsigned long type, actual phase value * 1000) <br> Frequency Value (4 bytes, unsigned long type, actual frequency value * 1000) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Voltage, Current Range Transmission | 0FH | No Parameters | Current Range (4 bytes, unsigned long type, current range value * 100) <br> Voltage Range (4 bytes, unsigned long type, voltage range value * 100) |
| Phase Sequence, Mode, Inductive/Capacitive Setting | 11H | Phase Sequence (2 bytes, unsigned int type): 0 = Positive Phase Sequence <br> 1 = Negative Phase Sequence <br> 2 = Any Phase Sequence <br> Power Mode (1 byte, unsigned char type): 0 = p3-4 <br> 1 = p3-2 <br> 2 = Q3-4 <br> 3 = Q3-2 <br> 4 = Single Phase Active <br> 5 = Single Phase Reactive <br> Inductive/Capacitive (1 byte, unsigned char type): 0 = Inductive <br> 1 = Capacitive | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Current, Voltage, Phase, Frequency Setting | 12H | Current Value (4 bytes, Float type) <br> Voltage Value (4 bytes, Float type) <br> Phase Value (4 bytes, Float type) <br> Frequency Value (4 bytes, Float type) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Voltage Harmonic Setting | 14H | Harmonic Amplitude (2 bytes, unsigned int type, amplitude * 100) <br> Harmonic Order (2 bytes, unsigned int type) <br> Harmonic Phase (2 bytes, unsigned int type, actual harmonic phase * 100) <br> Harmonic Mode (1 byte, unsigned char type): 1 = Normal Harmonic <br> 2 = Subharmonic <br> 3 = Even Harmonic <br> 4 = Odd Harmonic | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Current Harmonic Setting | 15H | Harmonic Amplitude (2 bytes, unsigned int type, amplitude * 100) <br> Harmonic Order (2 bytes, unsigned int type) <br> Harmonic Phase (2 bytes, unsigned int type, actual harmonic phase * 100) <br> Harmonic Mode (1 byte, unsigned char type): 1 = Normal Harmonic <br> 2 = Subharmonic <br> 3 = Even Harmonic <br> 4 = Odd Harmonic | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Reset Signal Deviation Setting | 16H | UA and Ub, UA and UC Phase Values (2 bytes) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Fundamental Wave Reset | 17H | No Parameters | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Voltage Value Percentage | 19H | Rated Voltage Percentage (4 bytes, unsigned long type, percentage * 10000) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Current Value Percentage | 1AH | Rated Current Percentage (4 bytes, unsigned long type, percentage * 10000) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Voltage Interruption | 22H | No Parameters | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Voltage Short-Time Interruption | 51H | Parameter (1 byte, unsigned char type): <br> 0: Rated frequency 50 Hz, short-time interruption for one cycle (20 ms) <br> 1: Rated frequency 60 Hz, short-time interruption for one cycle (16.67 ms) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Open-Circuit Detection | 23H | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Voltage Harmonic Superposition | 25H | Harmonic Amplitude (1 byte * 21 times, unsigned char type) <br> Harmonic Order (1 byte * 21 times, unsigned char type) <br> Harmonic Phase (2 bytes * 21 times, unsigned int type, actual harmonic phase * 10) <br> Total 89 bytes | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Current Harmonic Superposition | 26H | Harmonic Amplitude (1 byte * 21 times, unsigned char type) <br> Harmonic Order (1 byte * 21 times, unsigned char type) <br> Harmonic Phase (2 bytes * 21 times, unsigned int type, actual harmonic phase * 10) <br> Total 89 bytes | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Barcode Reading | 27H | Returns 20 ASCII barcode characters |
| Current Output | 28H | Current Value (4 bytes, Float type) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Voltage Output | 29H | Voltage Value (4 bytes, Float type) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Voltage Output | 2BH | Rated Voltage Value (4 bytes, Float type) <br> Voltage Percentage (4 bytes, Float type) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Current Output | 2AH | Rated Current Value (4 bytes, Float type) <br> Current Percentage (4 bytes, Float type) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Current, Voltage Transmission | 33h | Voltage (4 bytes, Float type) <br> Current (4 bytes, Float type) <br> Rated Voltage (4 bytes, Float type) <br> Rated Current (4 bytes, Float type) |
| Current Hard Range Table Transmission | 3CH | Capacitive Fine-Tuning Reset Signal Deviation (4 bytes, Float type) <br> Open-Circuit Current (4 bytes, Float type) <br> Standard Meter Current Hard Range (4 bytes * 3, Float type) <br> Signal Source Current Position Hard Range (4 bytes * 10, Float type) |
| Voltage Hard Range Table Reading | 3EH | Voltage Hard Range (4 bytes * 11, Float type) |
| Voltage Waveform Balance Reading | 44H | Voltage Waveform Balance (2 bytes, unsigned int type) <br> Current Waveform Balance (2 bytes, unsigned int type) <br> Password (2 bytes, unsigned int type) <br> Harmonic Flag (1 byte, unsigned char type): 0 = Present, 1 = Absent <br> Communication ID Code (1 byte, unsigned char type) <br> Inductive/Capacitive (1 byte, unsigned char type): 0 = Inductive, 1 = Capacitive <br> Clock Reset IO Direction (1 byte, unsigned char type): 0 = Output, 1 = Input <br> Current Range Mode (1 byte, unsigned char type) <br> Voltage Range Mode (1 byte, unsigned char type) <br> Gain Board CPU Type (1 byte, unsigned char type): 0 = at8051, 1 = st8051 |
| UA and Ub, UA and UC Phase Setting | 46H | Phase Value (4 bytes, Float type) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Phase Adjustment | 48H | Phase Value (4 bytes, Float type) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Fine-Tuning Parameter Reading | 42H | For example: <br> Fine-Tuning Parameter Reading (C Phase): <br> Send: DE 42 00 21 5A <br> Return: <br> DE 42 00 Frame Header <br> 00 00 00 00 0 Current Amplitude a y=bx+a <br> 3F 7F EC 56 0.9997 Current Amplitude b y=bx+a <br> 3F 80 00 00 1.0 Voltage Inductive Amplitude a y=bx+a <br> 3F 75 F6 FE 0.9608 Voltage Inductive Amplitude b y=bx+a <br> 3F A8 F5 C4 1.32 Phase Inductive Amplitude a y=x+a <br> 00 00 00 00 0 Frequency Amplitude a y=x+a <br> 43 96 00 00 300 Maximum Voltage 220*1.2=264v <br> 42 F0 00 00 120 Maximum Current 120 a <br> 3F 80 00 00 1.0 Corrected Frequency Value <br> 00 00 00 00 0 Voltage Capacitive Amplitude a y=bx+a <br> 3F 81 2A 2C 1.0091 Voltage Capacitive Amplitude b y=bx+a <br> 3F 4C CC CE 0.8 Phase Capacitive Amplitude a y=x+a <br> 00 00 00 00 0 Reset Signal Deviation <br> 60 07 CRC |
| Current Amplitude Fine-Tuning Base (4 bytes, Float type) <br> Current Amplitude Fine-Tuning Slope (4 bytes, Float type) <br> Voltage Inductive Fine-Tuning Base (4 bytes, Float type) <br> Voltage Inductive Fine-Tuning Slope (4 bytes, Float type) <br> Phase Inductive Fine-Tuning Base (4 bytes, Float type) <br> Frequency Fine-Tuning Base (4 bytes, Float type) <br> Maximum Voltage (4 bytes, Float type) <br> Maximum Current (4 bytes, Float type) <br> Corrected Frequency Value (4 bytes, Float type) <br> Voltage Capacitive Fine-Tuning Base (4 bytes, Float type) <br> Voltage Capacitive Fine-Tuning Slope (4 bytes, Float type) <br> Phase Capacitive Fine-Tuning Base (4 bytes, Float type) <br> Reset Signal Deviation Fine-Tuning (4 bytes, Float type) |
| Store Parameters | 03H | No Parameters | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Send Voltage Inductive Fine-Tuning Parameters | 04H | Voltage Inductive Fine-Tuning Slope (4 bytes, Float type, range 0.95-1.05) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Send Voltage Capacitive Fine-Tuning Parameters | 05H | Voltage Capacitive Fine-Tuning Slope (4 bytes, Float type, range 0.95-1.05) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Send Phase Inductive Fine-Tuning Parameters | 06H | Phase Inductive Fine-Tuning Base (4 bytes, Float type) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Send Phase Capacitive Fine-Tuning Parameters | 07H | Phase Capacitive Fine-Tuning Base (4 bytes, Float type) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Send Current Fine-Tuning Parameters | 08H | Current Fine-Tuning Slope (4 bytes, Float type, range 0.95-1.05) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| Send Frequency Fine-Tuning Parameters | 09H | Frequency Fine-Tuning Base (4 bytes, Float type, range -1—1.0) | WC OK (Command Accepted); <br> NO COMMAND (No such command); |
| (Check Bench Operation) <br> Current Gain Value, Current and Voltage Power Amplifier Output Voltage Value, Current Differential Pressure Value, Current Current and Voltage Hard Range Value, and Alarm Signal Reading | 40H | For example: Reading A Phase Parameters (33 bytes) <br> Send: DC 40 00 81 FA <br> Return: DC 40 1C 42 14 00 00 40 A9 CD 36 41 4C AC A9 42 8A 92 87 3F 80 00 00 43 7A 00 00 01 00 00 00 E9 3B |
| Data Analysis: <br> 42140000 Gain Data 37 (1—140) <br> 40A9CD36 Current Power Amplifier Output Voltage Value 5.3063V (34V) <br> 414CACA9 Voltage Power Amplifier Output Voltage Value 12.7922V (34V) <br> 428A9287 Current Differential Pressure Value 69.2862Mv (0-210) <br> 3F800000 Current Hard Range Value 1A <br> 437A0000 Current Voltage Hard Range Value 250V <br> 01 0=30v, 1=60v Matching Switch <br> 00 1 for Voltage Power Amplifier Overvoltage Protection, 0 Normal <br> 0 1 for Current Power Amplifier Overvoltage Protection, 0 Normal <br> 0 1 for Current Open-Circuit Protection, 0 Normal <br> E9 3B CRC |
| Current Gain Value (4 bytes, Float type) <br> Current Power Amplifier Output Voltage Value (4 bytes, Float type) <br> Voltage Power Amplifier Output Voltage Value (4 bytes, Float type) <br> Current Differential Pressure Value (4 bytes, Float type) <br> Current Hard Range Value (4 bytes, Float type) <br> Current Voltage Hard Range Value (4 bytes, Float type) <br> Matching Switch Status 0=30V, 1=60V <br> Alarm Signal unsigned char type (3 bytes) <br> Byte 1: 1 for Voltage Power Amplifier Overvoltage Protection, 0 Normal <br> Byte 2: 1 for Current Power Amplifier Overvoltage Protection, 0 Normal <br> Byte 3: 1 for Current Open-Circuit Protection, 0 Normal |
| (Read Bench Working Status, Added 6 Parameters) <br> Current Gain Value, Current and Voltage Power Amplifier Output Voltage Value, Current Differential Pressure Value, Current Current and Voltage Hard Range Value, Actual Input Value, MUTE Flag, and Alarm Signal Reading | 52H | For example: Reading A Phase Working Status (48 bytes) <br> Send: DC 52 00 8D 5A <br> Return: DC 52 2B 40 40 00 00 40 47 7C 69 42 00 2B 73 42 87 5D 33 41 20 00 00 43 7A 00 00 41 20 00 00 43 5C 00 00 42 70 00 00 00 00 00 01 00 00 00 4C 36 |
| Data Analysis: <br> 40400000 Gain Data 3 (1—140) <br> 40477C69 Current Power Amplifier Output Voltage Value 3.11697V (34V) <br> 42002B73 Voltage Power Amplifier Output Voltage Value 32.0424V (34V) <br> 42875D33 Current Differential Pressure Value 67.6823Mv (0-210) <br> 41200000 Current Hard Range Value 10A <br> 437A0000 Current Voltage Hard Range Value 250V <br> 41200000 Set Current Value 10A <br> 435C0000 Set Voltage Value 220V <br> 42700000 Set Phase Value 60 <br> 00 Current MUTE Switch 0=Open, 1=Closed <br> 00 Voltage MUTE Switch 0=Open, 1=Closed <br> 00 Gain Board Beeper Control 0=Off, 1=On <br> 01 Matching Switch 0=30v, 1=60v <br> 00 1 for Voltage Power Amplifier Overvoltage Protection, 0 Normal <br> 00 1 for Current Power Amplifier Overvoltage Protection, 0 Normal <br> 00 1 for Current Differential Pressure Protection, 0 Normal <br> 4C 36 CRC |
| Current Gain Value (4 bytes, Float type) <br> Current Power Amplifier Output Voltage Value (4 bytes, Float type) <br> Voltage Power Amplifier Output Voltage Value (4 bytes, Float type) <br> Current Differential Pressure Value (4 bytes, Float type) <br> Current Hard Range Value (4 bytes, Float type) <br> Current Voltage Hard Range Value (4 bytes, Float type) <br> Set Current Value (4 bytes, Float type) <br> Set Voltage Value (4 bytes, Float type) <br> Set Phase Value (4 bytes, Float type) <br> Current MUTE Switch unsigned char type, 1 byte: <br> Voltage MUTE Switch unsigned char type, 1 byte: <br> Gain Board Beeper Control unsigned char type, 1 byte: <br> Matching Switch Status 0=30V, 1=60V <br> Alarm Signal unsigned char type (3 bytes) <br> Byte 1: 1 for Voltage Power Amplifier Overvoltage Protection, 0 Normal <br> Byte 2: 1 for Current Power Amplifier Overvoltage Protection, 0 Normal <br> Byte 3: 1 for Current Differential Pressure Protection, 0 Normal |
| Read LED Layer 0 Parameters (Customer Usage Layer) | 49H | For example: Reading B Phase LED Layer 0 Parameters 73 bytes <br> Send: DD 49 00 D6 6A <br> Return: DD 49 44 56 45 52 33 2E 31 2D 32 3D 8F 5C 29 42 87 F8 05 3F 80 00 00 40 74 38 6B 41 B8 00 00 41 25 24 0A 42 70 00 00 41 D0 00 00 00 00 00 00 3F 80 00 00 00 00 00 00 00 00 00 00 46 96 00 00 42 BE 00 00 3C 23 D7 0A 7E 64 |
| Data Analysis: <br> DD 49 44 Frame Header <br> 56 45 52 33 2E 31 2D 32 VER3.1-2 Version Number <br> 3D 8F 5C 29 0.07 Current Hard Range Corresponding Differential Pressure Setting Value <br> 42 87 F8 05 67.9844 Locked Current Differential Pressure Value <br> 3F 80 00 00 1 Auto-Range Status Increase Current Value <br> 40 74 38 6B 3.81594 Current Power Amplifier Output Voltage Value <br> 41 B8 00 00 23 Auto-Range Status Increase Voltage Value <br> 41 25 24 0A 10.3213 Voltage Power Amplifier Output Voltage Value <br> 42 70 00 00 60 Matching Range Display <br> 41 D0 00 00 26 Current Gain Number Display <br> 00 00 00 00 0 158 Board and Gain Board Communication Status <br> 3F 80 00 00 1 Select Gain Board Chip <br> 00 00 00 00 0 Display City Power Frequency Value <br> 00 00 00 00 0 Voltage Between Arbitrary Phase Angle Setting <br> 46 96 00 00 19200 Communication Baud Rate Setting <br> 42 BE 00 00 95 Signal Source Rise and Fall Delay Coefficient <br> 3C 23 D7 0A 0.01 Phase Precision Selection <br> 7E 64 CRC |
| Parameter 0: CPU Program Version Number (8 bytes), unsigned char type, represented in ASCII decimal; <br> Parameters 1-15 are all (4 bytes), Float type... <br> Parameter 1: Current Hard Range Corresponding Differential Pressure Setting Value, <br> Parameter 2: Locked Current Differential Pressure Value Status, <br> Parameter 3: Increase Current Value, <br> Parameter 4: Current Power Amplifier Output Voltage Value, <br> Parameter 5: Increase Voltage Value, <br> Parameter 6: Voltage Power Amplifier Output Value, <br> Parameter 7: Matching Range Data, <br> Parameter 8: Current Gain Number, <br> Parameter 9: 158 Board and Gain Board Communication Status, 0 indicates normal communication, 1 indicates communication error, <br> Parameter 10: Select Gain Board Chip 0=AT89S51, 1=STC89C516RD, <br> Parameter 11: City Power Frequency Value, <br> Parameter 12: Phase Reset Signal Deviation Between UA and Ub and UC, <br> Parameter 13: Main Board Communication Baud Rate, <br> Parameter 14: Signal Source Rise and Fall Delay Coefficient, <br> Parameter 15: Phase Precision Selection (0=0.02, 1=0.01 two options). |
| Read LED Layer 1 Parameters (Current, Voltage, Phase, Frequency, Range Switching, Matching Setting Operation Layer) | 4AH | No Parameters <br> For example: Reading B Phase LED Layer 1 Parameters 89 bytes <br> Send: DD 4A 00 D6 9A <br> Return: DD 4A 54 42 C9 D5 5C 42 1F 5C D0 00 00 00 00 42 48 00 00 3F 80 00 00 42 66 EB 85 3F 80 00 00 41 B8 00 00 00 00 00 00 42 70 00 00 3F 80 00 00 3F 99 99 9A 00 00 00 00 42 88 38 A7 42 88 38 A7 40 74 80 65 41 25 80 C7 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 0B 77 |
| Data Analysis: <br> DD 4A 54 Frame Header <br> 42 C9 D5 5C 100.917 Set Current Amplitude Percentage <br> 42 1F 5C D0 39.8406 Set Voltage Amplitude Percentage <br> 00 00 00 00 0 Set Phase Amplitude <br> 42 48 00 00 50 Set Frequency Amplitude <br> 3F 80 00 00 1 Current Range Selection <br> 42 66 EB 85 57.73 Voltage Range Selection <br> 3F 80 00 00 1 Auto-Range Status Increase Current Value <br> 41 B8 00 00 23 Auto-Range Status Increase Voltage Value <br> 00 00 00 00 0 0 Automatic Gain Manual Gain Control <br> 42 70 00 00 60 Matching Control 60V Range/30 Range <br> 3F 80 00 00 1 Frequency Type <br> 3F 99 99 9A 1.2 Standard Range Control <br> 00 00 00 00 0 City Power Frequency Value <br> 42 88 38 A7 68.1106 Current Differential Pressure Value Correction <br> 42 88 38 A7 68.1106 Hard Range 10% Output Differential Pressure Value Correction <br> 40 74 80 65 3.82034 Current Power Amplifier Output Value <br> 41 25 80 C7 10.3439 Voltage Power Amplifier Output Value <br> 00 00 00 00 0 Current MUTE On/Off <br> 00 00 00 00 0 Voltage MUTE On/Off <br> 00 00 00 00 0 Gain Board Beeper Control <br> 00 00 00 00 0 Power Output of Stored Voltage, Current, and Frequency on Power-On, 0=Not Stored, 1=Stored <br> 0B 77 CRC | Data Parameters are all (4 bytes), Float type. <br> Parameter 0: Set Current Amplitude Percentage, <br> Parameter 1: Set Voltage Amplitude Percentage, <br> Parameter 2: Set Phase Amplitude, <br> Parameter 3: Set Frequency Amplitude, <br> Parameter 4: Output Current Range Value, <br> Parameter 5: Output Voltage Range Value, <br> Parameter 6: Input Current Value, <br> Parameter 7: Input Voltage Value, <br> Parameter 8: Gain Type 0=Automatic, 1-17 Manual, <br> Parameter 9: Matching Switch Value (60 or 30), <br> Parameter 10: Frequency Type (0=City Power Tracking, 1=Signal Source Frequency), <br> Parameter 11: Standard Meter Current Range Value, <br> Parameter 12: Set Frequency Value, <br> Parameter 13: Current Differential Pressure High-End Correction Value, <br> Parameter 14: Current Differential Pressure Low-End Correction Value, <br> Parameter 15: Corrected Current Power Amplifier Value, <br> Parameter 16: Corrected Voltage Power Amplifier Value, <br> Parameter 17: Current MUTE Switch 0=Open, 1=Closed, <br> Parameter 18: Voltage MUTE Switch 0=Open, 1=Closed, <br> Parameter 19: Gain Board Beeper Control 0=Off, 1=On, <br> Parameter 20: Power Output of Stored Voltage, Current, and Frequency on Power-On, Storage Flag 0=Not Stored, 1=Stored. |
| Read LED Layer 2 Parameters (Current Channel Setting Operation Layer) | 4BH | No Parameters <br> For example: Reading B Phase LED Layer 2 Parameters 41 bytes <br> Send: DD 4B 00 D7 0A <br> Return: DD 4B 24 42 C9 D5 5C 3F 80 00 00 00 00 00 00 3F 80 00 00 00 00 00 00 00 00 00 00 3F 7C ED 92 00 00 00 00 00 00 00 00 26 65 |
| Data Analysis: <br> DD 4B 24 Frame Header <br> 42 C9 D5 5C 100.917 Set Current Amplitude Percentage <br> 3F 80 00 00 1 Harmonic Mode <br> 00 00 00 00 0 Set Current Harmonic Amplitude <br> 3F 80 00 00 1 Set Current Harmonic Order <br> 00 00 00 00 0 Set Current Harmonic Phase <br> 00 00 00 00 0 Current DA DC Component Output Adjustment Value 3F 7C ED 92 0.988 Current DA Amplitude High-End Setting <br> 00 00 00 00 0 Current DA Amplitude Low-End Setting <br> 00 00 00 00 0 Current Feedback Mode <br> 26 65 CRC | Data Parameters are all (4 bytes), Float type. <br> Parameter 0: Set Current Amplitude Percentage, <br> Parameter 1: Harmonic Mode: (1 is Fundamental; 2 is Subharmonic; 3 is Even Harmonic; 4 is Odd Harmonic), <br> Parameter 2: Set Current Harmonic Amplitude, <br> Parameter 3: Set Current Harmonic Order, <br> Parameter 4: Set Current Harmonic Phase, <br> Parameter 5: Current DA DC Component Output Adjustment Value (Adjusted Here), <br> Parameter 6: Current DA Amplitude High-End Setting, <br> Parameter 7: Current DA Amplitude Low-End Setting, <br> Parameter 8: Current Feedback Mode (0-1). |
| Read LED Layer 3 Parameters (Voltage Channel Setting Operation Layer) | 4CH | No Parameters <br> For example: Reading B Phase LED Layer 3 Parameters 45 bytes <br> Send: DD 4C 00 D5 3A <br> Return: DD 4C 28 42 1F 5C D0 3F 80 00 00 00 00 00 00 3F 80 00 00 00 00 00 00 00 00 00 00 3F 80 00 00 3F 82 9C 77 00 00 00 00 3F 80 00 00 09 F7 |
| Data Analysis: <br> DD 4C 28 Frame Header <br> 42 1F 5C D0 39.8406 Set Voltage Amplitude Percentage <br> 3F 80 00 00 1 Harmonic Mode <br> 00 00 00 00 0 Set Voltage Harmonic Amplitude <br> 3F 80 00 00 1 Set Voltage Harmonic Order <br> 00 00 00 00 0 Set Voltage Harmonic Phase <br> 00 00 00 00 0 Voltage DA DC Component Output Adjustment Value <br> 3F 80 00 00 1 LC Selection 0=Inductive 1=Capacitive <br> 3F 82 9C 77 1.0204 Voltage DA Amplitude High-End Setting <br> 00 00 00 00 0 Voltage DA Amplitude Low-End Setting <br> 3F 80 00 00 1 Arbitrary Phase Angle Setting <br> 09 F7 CRC | Data Parameters are all (4 bytes), Float type. <br> Parameter 0: Set Voltage Amplitude Percentage, <br> Parameter 1: Harmonic Mode: (1 is Fundamental; 2 is Subharmonic; 3 is Even Harmonic; 4 is Odd Harmonic), <br> Parameter 2: Set Voltage Harmonic Amplitude, <br> Parameter 3: Set Voltage Harmonic Order, <br> Parameter 4: Set Voltage Harmonic Phase, <br> Parameter 5: Voltage DA DC Component Output Adjustment Value (Adjusted Here), <br> Parameter 6: LC Selection (0=Inductive 1=Capacitive), <br> Parameter 7: Voltage DA Amplitude High-End Setting, <br> Parameter 8: Voltage DA Amplitude Low-End Setting, <br> Parameter 9: Arbitrary Phase Angle Setting (0=A Phase 1=B Phase 2=C Phase). |
| Read LED Layer 4 Parameters (Phase, Frequency, Channel Setting Operation Layer) | 4DH | No Parameters <br> For example: Reading B Phase LED Layer 4 Parameters 57 bytes <br> Send: DD 4D 00 D4 AA <br> Return: DD 4D 30 42 C9 D5 5C 42 1F 5C D0 00 00 00 00 3F 80 00 00 3F 7A E1 48 3D CC CC CD 00 00 00 00 00 00 00 00 3D 8F 5C 29 00 00 00 00 46 2D 9C 00 00 00 00 00 17 CE |
| Data Analysis: <br> DD 4D 30 Frame Header <br> 42 C9 D5 5C 100.917 Set Current Amplitude Percentage <br> 42 1F 5C D0 39.8406 Set Voltage Amplitude Percentage <br> 00 00 00 00 0 Set Phase Amplitude <br> 3F 80 00 00 1 LC Selection 0=Inductive 1=Capacitive <br> 3F 7A E1 48 0.98 Phase Fine-Tuning Value <br> 3D CC CC CD 0.1 Voltage Phase Angle Adjustment Value <br> 00 00 00 00 0 Bench Frequency Fine-Tuning <br> 00 00 00 00 0 Clock Reset Signal Setting <br> 3D 8F 5C 29 1.0103e-007 Open-Circuit Detection Increase DA Current Amplitude Adjustment Value <br> 46 2D 9C 00 221 Communication Address <br> 00 00 00 00 0 Mode Switching <br> 46 2D 9C 00 11111 Power-On Times Setting <br> 00 00 00 00 0 Harmonic On/Off (0=On, 1=Off) <br> 17 CE CRC | Data Parameters are all (4 bytes), Float type. <br> Parameter 0: Set Current Amplitude Percentage, <br> Parameter 1: Set Voltage Amplitude Percentage, <br> Parameter 2: Set Phase Amplitude, <br> Parameter 3: LC Selection 0=Inductive 1=Capacitive, <br> Parameter 4: Phase Fine-Tuning Value, <br> Parameter 5: Phase Angle Adjustment Value Between UA and Ub and UC, <br> Parameter 6: Bench Frequency Fine-Tuning, <br> Parameter 7: Clock Reset Signal Setting 0=Output 1=Input, <br> Parameter 8: Open-Circuit Detection Increase DA Current Amplitude Adjustment Value, <br> Parameter 9: Communication Address (A Phase 220; B Phase 221; C Phase 222), <br> Parameter 10: Mode Switching P3-4/Q3-4/P3-2/Q3-2/P1-1, <br> Parameter 11: Digital=11111 indicates that the voltage signal source is not limited by power-on times, numerical value 0-400 indicates the limit of power-on times, <br> Parameter 12: Harmonic On/Off (0=Harmonic Output On, 1=No Harmonic Output). |
| Read LED Layer 5 Parameters (Current Hard Range Table Setting Operation Layer) | 4EH | No Parameters <br> For example: Reading A Phase LED Layer 5 Parameters 65 bytes <br> Send: DC 4E 00 85 9A <br> Return: DC 4E 3C 42 F0 00 00 42 C8 00 00 41 C8 00 00 41 20 00 00 40 A0 00 00 40 20 00 00 3F 80 00 00 3E 80 00 00 3D CC CC CD 3C 23 D7 0A 3A 83 12 6F 42 F0 00 00 41 40 00 00 3F 99 99 9A 00 00 00 00 B0 6F |
| Data Analysis: <br> DC 4E 3C Frame Header <br> 42 F0 00 00 120 Maximum Current Setting Value <br> 42 C8 00 00 100 Current Range 9 <br> 41 C8 00 00 25 Current Range 8 <br> 41 20 00 00 10 Current Range 7 <br> 40 A0 00 00 5 Current Range 6 <br> 40 20 00 00 2.5 Current Range 5 <br> 3F 80 00 00 1 Current Range 4 <br> 3E 80 00 00 0.25 Current Range 3 <br> 3D CC CC CD 0.1 Current Range 2 <br> 3C 23 D7 0A 0.01 Current Range 1 <br> 3A 83 12 6F 0.001 Current Range 0 <br> 42 F0 00 00 120 Standard Meter 100A Current Range Setting <br> 41 40 00 00 12 Standard Meter 10A Current Range Setting <br> 3F 99 99 9A 1.2 Standard Meter 1A Current Range Setting <br> 00 00 00 00 0 Current Measurement Range Setting <br> B0 6F CRC | Data Parameters are all (4 bytes), Float type. <br> Parameter 0: Maximum Current Setting Value, <br> Parameter 1: Current Range 9, <br> Parameter 2: Current Range 8, <br> Parameter 3: Current Range 7, <br> Parameter 4: Current Range 6, <br> Parameter 5: Current Range 5, <br> Parameter 6: Current Range 4, <br> Parameter 7: Current Range 3, <br> Parameter 8: Current Range 2, <br> Parameter 9: Current Range 1, <br> Parameter 10: Current Range 0, <br> Parameter 11: Standard Meter 100A Current Range Setting, <br> Parameter 12: Standard Meter 10A Current Range Setting, <br> Parameter 13: Standard Meter 1A Current Range Setting, <br> Parameter 14: Current Measurement Range Setting 0=(1mA-100A Range) 1=(10mA-200A Range). |
| Read LED Layer 6 Parameters (Voltage Hard Range Table Setting Operation Layer) | 4FH | No Parameters <br> For example: Reading A Phase LED Layer 6 Parameters 61 bytes <br> Send: DC 4F 00 84 0A <br> Return: DC 4F 38 43 96 00 00 42 66 EB 85 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 43 7A 00 00 42 66 EB 85 00 00 00 00 9D E3 |
| Data Analysis: <br> DC 4F 38 Frame Header <br> 43 96 00 00 300 Maximum Voltage Setting Value <br> 42 66 EB 85 57.73 Current Voltage Range Value <br> 00 00 00 00 0 Voltage Range 10 <br> 00 00 00 00 0 Voltage Range 9 <br> 00 00 00 00 0 Voltage Range 8 <br> 00 00 00 00 0 Voltage Range 7 <br> 00 00 00 00 0 Voltage Range 6 <br> 00 00 00 00 0 Voltage Range 5 <br> 00 00 00 00 0 Voltage Range 4 <br> 00 00 00 00 0 Voltage Range 3 <br> 43 7A 00 00 250 Voltage Range 1 <br> 42 66 EB 85 57.73 Voltage Range 0 <br> 00 00 00 00 0 Relay Board Type <br> 9D E3 CRC | Data Parameters are all (4 bytes), Float type. <br> Parameter 0: Maximum Voltage Setting Value, <br> Parameter 1: Current Voltage Range Value, <br> Parameter 2: Voltage Range 10, <br> Parameter 3: Voltage Range 9, <br> Parameter 4: Voltage Range 8, <br> Parameter 5: Voltage Range 7, <br> Parameter 6: Voltage Range 6, <br> Parameter 7: Voltage Range 5, <br> Parameter 8: Voltage Range 4, <br> Parameter 9: Voltage Range 3, <br> Parameter 10: Voltage Range 2, <br> Parameter 11: Voltage Range 1, <br> Parameter 12: Voltage Range 0, <br> Parameter 13: Relay Board Type: 0 indicates 130-2 Relay Board/1 indicates 130-3 Relay Board/2 reserved for expansion/3 indicates 130-2 and 173 combination. |
| Read LED Layer 7 Parameters (Current Hard Range Differential Pressure Setting Layer) | 50H | No Parameters <br> For example: Reading A Phase LED Layer 7 Parameters 57 bytes <br> Send: DC 50 00 8C 3A <br> Return: DC 50 34 3D 8F 5C 29 3D 8F 5C 29 3D 8F 5C 29 3D 8F 5C 29 3D 8F 5C 29 3D 8F 5C 29 3D 8F 5C 29 3D 23 D7 11 3D 8F 5C 29 3D 8F 5C 29 42 70 00 00 41 C8 00 00 42 84 A5 61 DC 07 |
| Data Analysis: <br> DC 50 34 Frame Header <br> 3D 8F 5C 29 0.07 Set Current Differential Pressure Value <br> 3D 8F 5C 29 0.07 Set Current Differential Pressure Value <br> 3D 8F 5C 29 0.07 Set Current Differential Pressure Value <br> 3D 8F 5C 29 0.07 Set Current Differential Pressure Value <br> 3D 8F 5C 29 0.07 Set Current Differential Pressure Value <br> 3D 8F 5C 29 0.07 Set Current Differential Pressure Value <br> 3D 8F 5C 29 0.07 Set Current Differential Pressure Value <br> 3D 23 D7 11 0.04 Set Current Differential Pressure Value <br> 3D 8F 5C 29 0.07 Set Current Differential Pressure Value <br> 3D 8F 5C 29 0.07 Set Current Differential Pressure Value <br> 42 70 00 00 60 Display Matching Range <br> 41 C8 00 00 25 Gain Value (1-170) <br> 42 84 A5 61 66.323 Current Differential Pressure Value Display <br> DC 07 CRC | Data Parameters are all (4 bytes), Float type. <br> Parameter 0: Set Current Differential Pressure Value (0.03-0.1), <br> Parameter 1: Set Current Differential Pressure Value (0.03-0.1), <br> Parameter 2: Set Current Differential Pressure Value (0.03-0.1), <br> Parameter 3: Set Current Differential Pressure Value (0.03-0.1), <br> Parameter 4: Set Current Differential Pressure Value (0.03-0.1), <br> Parameter 5: Set Current Differential Pressure Value (0.03-0.1), <br> Parameter 6: Set Current Differential Pressure Value (0.03-0.1), <br> Parameter 7: Set Current Differential Pressure Value (0.03-0.1), <br> Parameter 8: Set Current Differential Pressure Value (0.03-0.1), <br> Parameter 9: Set Current Differential Pressure Value (0.03-0.1), <br> Parameter 10: Display Matching Range (60/30), <br> Parameter 11: Gain Value (1-170), <br> Parameter 12: Current Differential Pressure Value Display. |

**9. Communication Board Instruction Code Table**

| Function | Instruction Code | Parameters | Return Data |
|----------|-------------------|------------|-------------|
| Error calculator Communication Switch Command | 01H | OK (Command Accepted); <br> NO COMMAND (No such command); |
| Signal Source, Power Consumption Meter Communication Switch Command | 02H | OK (Command Accepted); <br> NO COMMAND (No such command); |
| User 485 Communication Switch Command | 03H | OK (Command Accepted); <br> NO COMMAND (No such command); |
| GPS Communication Switch Command | 04H | OK (Command Accepted); <br> NO COMMAND (No such command); |
| Temperature and Humidity Meter Communication Switch Command | 05H | OK (Command Accepted); <br> NO COMMAND (No such command); |
| Standard Meter 485 Communication Switch Command | 06H | OK (Command Accepted); <br> NO COMMAND (No such command); |
| Standard Meter 232 Communication Switch Command | 07H | OK (Command Accepted); <br> NO COMMAND (No such command); |
| Communication Board P2 Port Status Transmission | 08H | P2 Port Status (1 byte, unsigned char type) |
| Communication Board P2 Port Status Setting | 09H | P2 Port Status (1 byte, unsigned char type) | OK (Command Accepted); <br> NO COMMAND (No such command); |
| P20 Port Clear | 0AH | OK (Command Accepted); <br> NO COMMAND (No such command); |
| P20 Port Set | 0BH | OK (Command Accepted); <br> NO COMMAND (No such command); |
| Error calculator Communication Switch Command | 0CH | OK (Command Accepted); <br> NO COMMAND (No such command); |
| Current Loop 2 Selection | 0DH | OK (Command Accepted); <br> NO COMMAND (No such command); |
| Current Loop 1 Selection | 0EH | OK (Command Accepted); <br> NO COMMAND (No such command); |
| Current Three-Loop Control | 0FH | Value=1 selects Loop A <br> Value=2 selects Loop B <br> Value=3 selects Loop C | OK (Command Accepted); <br> NO COMMAND (No such command); |
| Current Three-Loop Status Reading | 10H | Current Three-Loop Status (1 byte), unsigned char type: <br> Value=0 no control <br> Value=1 selects Loop A <br> Value=2 selects Loop B <br> Value=3 selects Loop C |
| Note: P2 Port Function Definition: <br> P20 Monitor Meter Reading Control, logic 0 for no reading, logic 1 for reading <br> P21 High Voltage Control, logic 0 for on, logic 1 for off <br> P22 High Frequency Pulse Selection, logic 0 for using K3 standard meter as reference for multifunction testing (Dalian EMAIL), logic 1 for using RM11 standard meter as reference for single-phase bench calibration with K3 as monitor meter |

**10. Error calculator Instruction Code Table**

**10.1. Broadcast Instructions**

| Function | Instruction Code | Parameters | Return Data |
|----------|-------------------|------------|-------------|
| Error Display Precision | 0DH | Decimal Point Position (1 byte: 0=Pulse Count; 1=One Digit; 2=Two Digits; 3=Three Digits; 4=Four Digits) | WC OK (Command Accepted) |
| User 485 Switch | 0EH | Switch Status (1 byte: 0=Off; 1=On) | WC OK (Command Accepted) |
| Bench Difference | 0FH | Bench Difference Data (4 bytes), signed long type | WC OK (Command Accepted) |
| High Frequency Error Test Setting | 15H | Number of Turns (2 bytes) unsigned int type <br> Standard Expected Count (4 bytes) unsigned long type <br> Signal Channel (1 byte) unsigned char type <br> Pulse Mode (1 byte) unsigned char type: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating <br> Error Upper Limit (4 bytes) unsigned long type <br> Error Lower Limit (4 bytes) unsigned long type | WC OK (Command Accepted) |
| Basic Error Test | 16H | Number of Turns (2 bytes) unsigned int type <br> Standard Expected Count (4 bytes) unsigned long type <br> Signal Channel (1 byte) unsigned char type <br> Pulse Mode (1 byte) unsigned char type: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating <br> Error Upper Limit (4 bytes) unsigned long type <br> Error Lower Limit (4 bytes) unsigned long type | WC OK (Command Accepted) |
| Start Test | 17H | Start Time (2 bytes); <br> Pulse Judgment Count (1 byte); <br> Signal Channel (1 byte); <br> Pulse Mode (1 byte: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating). | WC OK (Command Accepted) |
| Creep Test | 18H | Creep Time (2 bytes); <br> Signal Channel (1 byte); <br> Pulse Mode (1 byte: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating). | WC OK (Command Accepted) |
| Color Mark | 1CH | Signal Channel (1 byte); <br> Pulse Mode (1 byte: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating). | WC OK (Command Accepted) |
| Walk Test | 1DH | Walk Test Pulse Count (4 bytes); <br> Signal Channel (1 byte); <br> Pulse Mode (1 byte: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating). | WC OK (Command Accepted) |
| Pulse Width | 20H | Signal Channel (1 byte); <br> Pulse Mode (1 byte: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating). | WC OK (Command Accepted) |
| Pulse Amplitude | 21H | Signal Channel (1 byte); <br> Pulse Mode (1 byte: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating). | WC OK (Command Accepted) |
| Open-Circuit Detection Setting | 29H | WC OK (Command Accepted) |
| Error Stop | 2AH | WC OK (Command Accepted) |
| Frequency Division Coefficient Setting | 2CH | Frequency Division Coefficient (2 bytes), values 1, 16, 4096 | WC OK (Command Accepted) |
| Ratio Meter | 2FH | Photoelectric Count (2 bytes) unsigned int type <br> Pulse Counter (4 bytes) unsigned long type <br> Signal Channel (1 byte) unsigned char type <br> Pulse Mode (1 byte) unsigned char type: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating | WC OK (Command Accepted) |
| Color Mark Type Setting | 30H | Color Mark Type (1 byte), 0=Current 1=Voltage | WC OK (Command Accepted) |
| Stop Walk Test Control | 31H | WC OK (Command Accepted) |
| Walk Test Energy Start | 32H | WC OK (Command Accepted) |
| Standard Meter Constant Setting | 33H | Standard Meter Constant (4 bytes) | WC OK (Command Accepted) |
| Photoelectric Head Total Reset | 36H | WC OK (Command Accepted) |
| Time Walk Test Setting | 39H | Time (2 bytes) unsigned int type <br> Signal Channel (1 byte) unsigned char type <br> Pulse Mode (1 byte) unsigned char type: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating | WC OK (Command Accepted) |
| Energy Switching | 3AH | Signal Channel (1 byte) unsigned char type <br> Pulse Mode (1 byte) unsigned char type: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating | WC OK (Command Accepted) |
| Zero Cut Setting | 3BH | Zero Cut Flag (1 byte) unsigned char type, values 0 or 1 | WC OK (Command Accepted) |
| Color Mark Setting Command | 3DH <br> 3EH | Signal Channel (1 byte) unsigned char type <br> Pulse Mode (1 byte) unsigned char type: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating | WC OK (Command Accepted) |
| User 485 Switch | 3FH | Switch Status (1 byte: 0=Off; 1=On) | WC OK (Command Accepted) |

**10.2. Single-Step Instructions**

| Function | Instruction Code | Parameters | Return Data |
|----------|-------------------|------------|-------------|
| Communication Tag Clear | 0AH | WC OK (Command Accepted) |
| Error Reading | 0BH | No Parameters | Busy (Busy, processing); <br> NO COMMAND (No such command); <br> CRCERROR (CRC error); <br> END (Cancel); <br> If correct, returns 13 data points, where ASCII codes 3-9 are error data. |
| Read Color Mark Result | 0BH | No Parameters | Correctly returns 13 data points, where ASCII codes 5-9 are processing results. |
| Read Creep/Start Test Result | 0BH | No Parameters | Correctly returns 13 data points, where ASCII codes 3-9 are creep/start test processing results. |
| Set Decimal Places and Start Measurement | 0DH | Decimal Point Position (1 byte: 0=Pulse Count; 1=One Digit; 2=Two Digits; 3=Three Digits; 4=Four Digits) | WC OK (Command Accepted) |
| User 485 Switch | 0EH | Switch Status (1 byte: 0=Off; 1=On) | WC OK (Command Accepted) |
| Bench Difference | 0FH | Bench Difference Data (4 bytes) | WC OK (Command Accepted) |
| High Frequency Error Test Setting | 15H | Number of Turns (2 bytes) unsigned int type <br> Standard Expected Count (4 bytes) unsigned long type <br> Signal Channel (1 byte) unsigned char type <br> Pulse Mode (1 byte) unsigned char type: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating <br> Error Upper Limit (4 bytes) unsigned long type <br> Error Lower Limit (4 bytes) unsigned long type | WC OK (Command Accepted) |
| Basic Error Test | 16H | Number of Turns (2 bytes) unsigned int type <br> Standard Expected Count (4 bytes) unsigned long type <br> Signal Channel (1 byte) unsigned char type <br> Pulse Mode (1 byte) unsigned char type: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating <br> Error Upper Limit (4 bytes) unsigned long type <br> Error Lower Limit (4 bytes) unsigned long type | WC OK (Command Accepted) |
| Start Test | 17H | Start Time (2 bytes); <br> Pulse Judgment Count (1 byte); <br> Signal Channel (1 byte); <br> Pulse Mode (1 byte: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating). | WC OK (Command Accepted) |
| Creep Test | 18H | Creep Time (2 bytes); <br> Signal Channel (1 byte); <br> Pulse Mode (1 byte: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating). | WC OK (Command Accepted) |
| Maximum Demand | 19H | Standard Meter Constant (14 bytes); <br> Demand Period Time (1 byte); <br> Sliding Difference Count (1 byte) | WC OK (Command Accepted) |
| Maximum Demand Data Reading | 1AH | Correctly returns 20 data points, where ASCII codes 3-17 are maximum demand data. |
| Demand Period Measurement | 1BH | Standard Expected Count (4 bytes) unsigned long type <br> Signal Channel (1 byte) unsigned char type <br> Pulse Mode (1 byte) unsigned char type: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating | WC OK (Command Accepted) |
| Color Mark | 1CH | Signal Channel (1 byte); <br> Pulse Mode (1 byte: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating). | WC OK (Command Accepted) |
| Walk Test | 1DH | Walk Test Pulse Count (4 bytes); <br> Signal Channel (1 byte); <br> Pulse Mode (1 byte: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating). | WC OK (Command Accepted) |
| Walk Test Reading | 1EH | No Parameters | Correctly returns 20 data points, where ASCII codes 3-17 are walk test data. |
| Daily Time Error | 1FH | Input Frequency (4 bytes); <br> Signal Channel (1 byte); <br> Pulse Mode (1 byte: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating). | WC OK (Command Accepted) |
| Pulse Width | 20H | Signal Channel (1 byte); <br> Pulse Mode (1 byte: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating). | WC OK (Command Accepted) |
| Pulse Amplitude | 21H | Signal Channel (1 byte); <br> Pulse Mode (1 byte: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating). | WC OK (Command Accepted) |
| Pulse Accumulation | 23H | No Parameters | WC OK (Command Accepted) |
| Accumulated Pulse Reading | 24H | No Parameters | Correctly returns 20 data points, where ASCII codes 3-17 are accumulated pulse count. |
| Color Mark Current Switching | 25H | Switch Status (1 byte: 0=Off; 1=On) | WC OK (Command Accepted) |
| Read Current Switching Status | 26H | Data Return: On="ON" <br> Off="OFF" |
| Total Color Mark Switch Setting | 27H | Switch Status (1 byte: 1=Off; 0=On) | WC OK (Command Accepted) |
| Walk Test Reset | 28H | Walk Test Pulse Count (4 bytes) | WC OK (Command Accepted) |
| Open-Circuit Detection Setting | 29H | WC OK (Command Accepted) |
| Error Stop | 2AH | WC OK (Command Accepted) |
| Walk Test Voltage Test | 2BH | Walk Test Flag (1 byte), 0=Positive Walk Pulses 1=Positive Walk Degrees <br> Error Flag (1 byte), 0=Calculate Error 1=Do Not Calculate Error <br> Meter Constant (4 bytes) <br> Pulse Channel (1 byte) <br> Pulse Mode (1 byte: 0=External Pull-Up; 1=External Pull-Down; 2=Internal Pull-Up; 3=Internal Pull-Down; 4=Internal Floating) <br> Bottom Degree Pulse Count (4 bytes), unsigned long type <br> Full Degree Pulse Count (4 bytes), unsigned long type <br> Upper Error Limit (4 bytes), signed long type <br> Lower Error Limit (4 bytes), signed long type <br> Walk Test Display Recognition Code (1 byte) | WC OK (Command Accepted) |
| PC Machine Sends Display Error calculator | 2EH | Display Content, 8-bit ASCII | WC OK (Command Accepted) |
| Ratio Meter | 2FH | Photoelectric Count (2 bytes) unsigned int type <br> Pulse Counter (4 bytes) unsigned long type <br> Signal Channel (1 byte) unsigned char type <br> Pulse Mode (1 byte), unsigned char type: 0=External Pull-Up <br> 1=External Pull-Down <br> 2=Internal Pull-Up <br> 3=Internal Pull-Down <br> 4=Internal Floating | WC OK (Command Accepted) |
| Display Board Content Display | 30H | 1st Error calculator ID Number (1 byte), unsigned char type <br> 1st Error calculator Display Content (1 byte*8), 8-bit ASCII <br> 2nd Error calculator ID Number (1 byte) unsigned char type <br> 2nd Error calculator Display Content (1 byte*8), 8-bit ASCII <br> 3rd Error calculator ID Number (1 byte) unsigned char type <br> 3rd Error calculator Display Content (1 byte*8), 8-bit ASCII <br> 4th Error calculator ID Number (1 byte) unsigned char type <br> 4th Error calculator Display Content (1 byte*8), 8-bit ASCII <br> 5th Error calculator ID Number (1 byte) unsigned char type <br> 5th Error calculator Display Content (1 byte*8), 8-bit ASCII <br> 6th Error calculator ID Number (1 byte) unsigned char type <br> 6th Error calculator Display Content (1 byte*8), 8-bit ASCII | WC OK (Command Accepted) |
| Electronic Pulse Accumulator Display | 32H | Display Content, 8-bit ASCII | WC OK (Command Accepted) |
| Standard Meter, Relative Meter, Meter Energy Value | 33H | Display Content, 8-bit ASCII | WC OK (Command Accepted) |
| Maximum Demand Storage Display | 34H | Display Content, 8-bit ASCII | WC OK (Command Accepted) |
| Maximum Demand Display | 35H | Display Content, 8-bit ASCII | WC OK (Command Accepted) |
| Photoelectric Head Reset | 36H | WC OK (Command Accepted) |
| Voltage Color Mark | 37H | Voltage Color Mark Flag (1 byte) unsigned char type | WC OK (Command Accepted) |
| Time Walk Test | 39H | Start Time (2 bytes); <br> Signal Channel (1 byte); unsigned char type <br> Pulse Mode (1 byte), unsigned char type: 0=External Pull-Up <br> 1=External Pull-Down <br> 2=Internal Pull-Up <br> 3=Internal Pull-Down <br> 4=Internal Floating | WC OK (Command Accepted) |

**11. Power Consumption Meter Instruction Code Table**

| Function | Instruction Code | Parameters | Return Data |
|----------|-------------------|------------|-------------|
| Energy Parameter Reading | 01H | No Parameters | Actual Voltage Value (4 bytes), Float type <br> Actual Current Value (4 bytes), Float type <br> Actual Apparent Power (4 bytes), Float type <br> Actual Reactive Power (4 bytes), Float type <br> Actual Active Power (4 bytes), Float type <br> Power Factor (4 bytes), Float type <br> Frequency (4 bytes), Float type <br> Phase (4 bytes), Float type |