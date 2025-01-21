Note: This function is only available for G-type bench.

# General Info
The EEM software includes automatic current loop switching and is compatible with dynamic libraries. For instance, the toolkit can send commands through Ethernet to control up to 8 current circuits. It showcases 3 different current circuits, as illustrated in the screenshot below.

![image](https://github.com/user-attachments/assets/342c23bc-d8b4-44d9-b61a-faab9d124466)
The following is the communication protocol program output (in hexadecimal)
* read version information

![image](https://github.com/user-attachments/assets/10805af2-629e-4865-906c-c802c0146a1c)
```
Command(hex) of version: : 47 45 4E 59 2D 34 38 30 00 00 0E 00 D7 17
Type-G socket buff:  47 45 4E 59 2D 34 38 30 00 80 20 00 56 31 2E 30 2E 30 20 4A 75 6E 20 32 37 20 32 30 32 33 FD EF
Version: V1.0.0 Jun 27 2023

```
* read status of current circuits

![image](https://github.com/user-attachments/assets/5257af14-170d-441e-8f5e-92d7f40ff556)
```
Command(hex) of status: 47 45 4E 59 2D 34 38 30 02 00 0E 00 D6 AF
Type-G socket buff:  47 45 4E 59 2D 34 38 30 02 80 0F 00 03 16 9F
```
* do switching of loop L1

![image](https://github.com/user-attachments/assets/a2d98771-7191-4cdf-8e3e-c39d125c154e)
```
Command(hex) of P/N switching: 47 45 4E 59 2D 34 38 30 01 00 0F 00 01 FA 9E
Type-G socket buff:  47 45 4E 59 2D 34 38 30 01 80 10 00 4F 4B 6D DE
```
* do switching of loop L2

![image](https://github.com/user-attachments/assets/05abd937-2f44-49d0-9052-1bf8c01ce766)
```
Command(hex) of P/N switching: 47 45 4E 59 2D 34 38 30 01 00 0F 00 02 BA 9F
Type-G socket buff:  47 45 4E 59 2D 34 38 30 01 80 10 00 4F 4B 6D DE
```
* do switching of loop L3

![image](https://github.com/user-attachments/assets/bc037d22-cc81-4dbd-b563-f0d33b4568f0)
```
Command(hex) of P/N switching: 47 45 4E 59 2D 34 38 30 01 00 0F 00 03 7B 5F
Type-G socket buff:  47 45 4E 59 2D 34 38 30 01 80 10 00 4F 4B 6D DE
```

# Where are the API functions?
Ensure the latest version of EEM is installed. The devicecontrol.dll dynamic library in the installation directory includes the necessary functions.

API functions are included as follows:

`SwitchCurrentLoop4Geny480；`
in which the prototypes of these functions are listed below.

`function SwitchCurrentLoop4Geny480(Loopid : Integer ): Boolean; stdcall ; export; `

# Function and parameter description
### SwitchCurrentLoop4Geny480 is designed to facilitate the switching of current loops, utilizing specific parameters.
Loopid: This refers to a sequence of loop numbers ranging from 1 to 8.


  