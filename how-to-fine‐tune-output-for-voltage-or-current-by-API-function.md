Note: for D-Type bench only

---

### General  
The EEM software provides API functions to implement the output of calibrated voltage and current. The following figure illustrates the functions implemented by the toolkit program:  

![image-20241019111116744](https://github.com/user-attachments/assets/4faea0b5-d9dd-4d6c-aede-294ce91d1170)

---

### Where are the API functions?  
To use these functions, the latest version of EEM must be installed. The dynamic library file `devicecontrol.dll`, located in the installation directory, contains the relevant functions.  

The API functions available include:  
- `VoltageFinetune`  
- `CurrentFinetune`  
- `WriteVoltageFinetuneValue`  
- `WriteCurrentFinetuneValue`  

The prototypes of these functions are as follows:  

```pascal
function VoltageFinetune(Comport, Index: Integer; aValueK, aERR: Double): Double; stdcall; export;  
function CurrentFinetune(Comport, Index: Integer; aValueK, aERR: Double): Double; stdcall; export;  
function WriteVoltageFinetuneValue(Comport, Index: Integer; value: Double): Integer; stdcall; export;  
function WriteCurrentFinetuneValue(Comport, Index: Integer; value: Double): Integer; stdcall; export;  
```  

---

### Function and Parameter Descriptions  

#### 1. VoltageFinetune  
This function fine-tunes the calibration voltage output.  

**Parameters:**  
- **Comport:** Serial communication port for PC communication (e.g., 1, 2, 3... 255).  
- **Index:** Specifies the phase:  
  - `0`: Phase A  
  - `1`: Phase B  
  - `2`: Phase C  
- **aValueK:** Fine-tuning value, limited to the range (0.95, 1.05). The initial default value is `1`. This function returns a new fine-tuned value.  
- **aERR:** Relative error of the voltage indication reading. For example, if the output is 220V and the reading from a standard meter is 220.05, the error (\[%\]) is calculated as:  
  \[
  \text{Error (\%)} = \frac{220.05 - 220}{220} \times 100
  \]  

**Return Values:**  
The function returns the new fine-tuning value. If the returned value is within the range (0.95, 1.05), the function `WriteVoltageFinetuneValue` can be called to write the new fine-tuning value to the 158 motherboard.  

---

#### 2. CurrentFinetune  
This function is similar to `VoltageFinetune` but applies to current parameters.  

---

#### 3. WriteVoltageFinetuneValue  
This function writes the new fine-tuning value for voltage.  

**Parameters:**  
- **Comport:** Same as above.  
- **Index:** Same as above.  
- **Value:** The new fine-tuning value, which must be in the range (0.95, 1.05).  

**Return Values:**  
- Returns `0` if the function succeeds.  
- Returns a nonzero value if the function fails.  

---

#### 4. WriteCurrentFinetuneValue  
This function is similar to `WriteVoltageFinetuneValue` but applies to current parameters.  

--- 
