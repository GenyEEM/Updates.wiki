## how to fine-tune output for voltage or current by API function

### general

The EEM software provides API functions to implement the output of calibrated voltage and current. The following figure shows the functions implemented by the toolkit program.

![image-20241019111116744](https://github.com/user-attachments/assets/4faea0b5-d9dd-4d6c-aede-294ce91d1170)

### where are the API functions?

It requires the latest version of EEM to be installed. The dynamic library file devicecontrol.dll in the installation directory contains the relevant functions.

API functions are included as follows:

`VoltageFinetune, CurrentFinetune, WriteVoltageFinetuneValue,WriteCurrentFinetuneValue;`

in which the  prototypes of these functions are listed below.

`function VoltageFinetune(Comport, Index: Integer; aValueK, aERR : Double ) : Double; stdcall; export;`

`function CurrentFinetune(Comport, Index: Integer; aValueK, aERR : Double ) : Double; stdcall; export;`

`function WriteVoltageFinetuneValue(Comport,index: Integer; value : Double ) : Integer; stdcall; export;`

`function WriteCurrentFinetuneValue(Comport,index: Integer; value : Double ) : Integer; stdcall; export;`

### Function and parameter description

1. VoltageFinetune

   Fine-tuning of the calibration voltage output, where the parameters

   - Comport:  Serial communication port for PC communication e.g. 1, 2, 3 .. 255;

   - Index:  (0,1,2) ,  0: phase A,  1: phase B, 2: phase C;

   - aValueK: Fine-tuning value, the range of which is limited to(0.95, 1.05),  The initial default value is 1. This function returns a new fine-tuned value;

   -  aERR : Relative error of voltage indication reading, for example, if the output is 220V and the reading from a standard meter is 220.05, errs (%) = (220.05-220) *100 / 220;

   - **Return Values**

     The function returns, new fine-tuning value and it will output the fine-tuning. If the returned value is within the range(0.95, 1.05), the function `WriteVoltageFinetuneValue` can be called to write the new fine-tuning value to the 158 motherboard.

2. CurrentFinetune

   Same as voltage parameters

3. WriteVoltageFinetuneValue

   - Comport, Index:  as same as above

   - Value :  the new fine-tuning value which should be in range (0.95, 1.05)

   - **Return Values**

     If the function succeeds, the return value is zero.
     If the function fails, the return value is nonzero. 

4. WriteCurrentFinetuneValue

   Same as voltage parameters