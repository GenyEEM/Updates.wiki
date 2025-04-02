

## Basic Information

- **Code**: YC-5  
- **Model**: YC1891D - 48  
- **Factory No.**: 0109080  
- **Factory Date**: 2009-10  

- **Test Tool Program**: GENY Toolkit  
  - **Program File Name**: Yc189d_toolkit.exe  
  - **File Version**: 1.1.4.40  
  - Software screenshot as shown below:  
    
![image-20250402065949253](https://github.com/user-attachments/assets/2510b242-2a69-434c-b571-6fc998197f29)


---

## Testing Process

The communication test involves using the tool to perform the following tasks:  

- Test bench communication test  
- Measurement mode switching for the standard meter  
- Error reading and testing for the error calculation board  

### Test Bench Communication Test

Navigate to the first page of the tool, **[COMM test n Basic]**, to perform the communication test. Configure the serial ports for both the test bench and the standard meter as shown below:  

![image-20250402071450149](https://github.com/user-attachments/assets/1d850ae8-0cc6-40be-93fc-2c399ed79c11)

---

### Measurement Mode Switching for the Standard Meter

Switch to another page, **[Power source]**, to change the measurement mode of the standard meter. For example, to switch to the reactive power measurement mode, follow these steps:  

1. Select the wiring method: **"Q-1 Reactive power"**  
2. Choose the standard meter model: **"SZ01-K3D"** or **"SZ01-K3F"**  
3. Click the button **"sync. Wire Mode"** and confirm the dialog box that appears  
4. Check the returned information: **">>"** indicates success. The status light on the standard meter will change, as shown in the image below:  

---

### Error Reading Test

Switch to another page, **[Error calc. (Type d)]**, to perform error data reading tests. First, set the address of the LED display pulse board associated with the error calculator. The LED display on the meter rack shows **"F1...F48"**, indicating addresses **"1..48"**. Each error calculator can connect up to 6 LED boards, depending on the model configuration. The tool can automatically read the current configuration, as shown below. The numbers separated by commas represent the addresses of the first LED board for each error calculator.  

![image-20250402115519988](https://github.com/user-attachments/assets/1ba04f9d-8f50-40b9-ad16-2845dc2a2294)

Sample data readback:  
Data from 6 positions will be read back at once, as follows. The bold text represents the string returned by the API function:  

- pos#1: **1,p0  f1**  
- pos#2: **2,p0  f2**  
- pos#3: **3,p0  f3**  
- pos#4: **4,p0  f4**  
- pos#5: **5,p0  f5**  
- pos#6: **6,p0  f6**  

Using position #3 as an example, the displayed data is described below:  

1. **Initial State**  
   - pos#3: **1,p0  f1**  

2. **Entering Error Mode State**  
   - pos#3: **3,n=3**  

3. **Displaying Error**  
   - The first error is a large outlier and can be discarded:  
     - pos#3: **3,{2+103348**  

4. **Correct Error**  
   - pos#3: **3,{2+0.0765**

---

## API Function Call Explanation

The toolkit program utilizes the dynamic library file named `ctrcomm.dll`, version `2.2.0.47`, which can be downloaded from [[github/genyeem](https://github.com/genyeem)](https://github.com/genyeem).

Below is a sample program demonstrating the three processes described earlier. The sample is written in **Pascal** as a reference.

---

### Sample Code for Test Bench Communication Test

```pascal
procedure TForm1.openbox(const Channel: TGenyChannel);
var
  s: WideString;
begin
  geny_api := CoYCIVCtrClass.Create;
  s := geny_comm_setting;
  s := geny_api.openbox(RzSpinEdit1.IntValue, Channel, s);
  Sleep(500);
  RzMemo1.Lines.add(format('%s:  %s', [TimeToStr(now()), s]));
end;
```

**Parameter Descriptions**:

- `geny_comm_setting`: A variable that must hold the serial port setting string, typically `19200,n,8,2`.
- `Channel`: An integer value representing the internal communication channel:
  - `1`: Error calculator system  
  - `2`: Power source  
  - `7`: Reference standard meter  

When the API function returns `>>`, the communication is successful; otherwise, it fails.

---

### Sample Code for Measurement Mode Switching for RSM

```pascal
function TForm1.SyncRefMeter(port: integer; strMode: string; Level: double): boolean;
var
  PortID: Smallint;
  CMC: WideString;
  IsYouGong: WordBool;
  StandardCS: double;
  CLever: WideString;
  procedure ChangeClever();
  begin
    if Level <= 0.8 then
      CLever := '0.8'
    else
      CLever := '160'
  end;
begin
  PortID := port;
  CMC := strMode;
  IsYouGong := not (Pos('R', strMode) > 0);

  with RzRadioGroup5 do
    if Buttons[0].Checked or Buttons[2].Checked then
      CLever := FloatToStr(Level)           // For -K3D / K6D
    else if Buttons[1].Checked then
      CLever := FloatToStr(Level / 2)       // For K3F
    else if Buttons[3].Checked then
      ChangeClever;                         // For K8F

  if RzSpinEdit1.IntValue = RzSpinEdit7.IntValue then
    openbox(7);

  Result := geny_api.K6D_SetLevel(PortID, CMC, IsYouGong, CLever, StandardCS);

  if not Result then
    RzMemo1.Lines.add('Error during synchronization of reference meter');
end;
```

The code uses the API function `K6D_SetLevel` to synchronize the reference meter with the same mode as the power source and set the current terminal to the correct range.

**Parameter Descriptions**:

- `CMC`: A string specifying the measurement mode:
  - `4WA`: Single/three-phase 4-wire active power  
  - `4WR`: Single/three-phase 4-wire reactive power  
  - `3WA`: Three-phase 3-wire active power  
  - `3WR`: Three-phase 3-wire reactive power  
- `IsYouGong`: A Boolean value where `true` indicates active power and `false` indicates reactive power.
- `CLever`: A string representing the current amplitude value.

---

### Sample Code for Error Reading Test

```pascal
procedure TForm1.ErrRead(portId: integer; HeadPos: integer);
var
  ArrayData: array[1..6] of WideString;
  s: WideString;
  i: integer;
begin
  s := geny_api.ErrCounterReadDataAll(portId, geny_comm_setting, HeadPos, ArrayData[1], ArrayData[2], ArrayData[3], ArrayData[4], ArrayData[5], ArrayData[6], 4, 1);
  if SameText(reply_geny, s) then
    for i := 1 to 6 do
      RzMemo1.Lines.add(format('pos#%d: %s', [i, ArrayData[i]]))
  else
    RzMemo1.Lines.add('Failed to read data for: ' + s);
end;
```

This code uses the API function `ErrCounterReadDataAll` to read error data from the error calculator.

**Parameter Descriptions**:

- `portId`: The port ID for communication.
- `HeadPos`: The starting position of the LED board.  
- `ArrayData`: An array to store the returned data for up to 6 positions.  

If the returned string matches the expected response (`reply_geny`), the data for each position is displayed; otherwise, an error message is logged.