Note: This function is only available for G-type bench.

# General Info
The EEM software includes automatic current loop switching and is compatible with dynamic libraries. For instance, the toolkit can send commands through Ethernet to control up to 8 current circuits. It showcases 3 different current circuits, as illustrated in the screenshot below.

![image](https://github.com/user-attachments/assets/342c23bc-d8b4-44d9-b61a-faab9d124466)

# Where are the API functions?
Ensure the latest version of EEM is installed. The devicecontrol.dll dynamic library in the installation directory includes the necessary functions.

API functions are included as follows:

`SwitchCurrentLoop4Geny480；`
in which the prototypes of these functions are listed below.

`function SwitchCurrentLoop4Geny480(Loopid : Integer ): Boolean; stdcall ; export; `

# Function and parameter description
### SwitchCurrentLoop4Geny480 is designed to facilitate the switching of current loops, utilizing specific parameters.
Loopid: This refers to a sequence of loop numbers ranging from 1 to 8.


  