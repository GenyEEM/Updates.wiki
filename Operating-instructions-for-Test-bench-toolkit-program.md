
### **Introduction to Software Operation**

- **Program File Name**: `Yc189d_toolkit_GENY.exe`  
- **Program File Version**: `1.1.3.16`  
- **Test Bench COM Port**: `2`  

### **Communication Test**

1. **Single-Thread Mode**:  
   After clicking the **[Start Test]** button, the log view will return **`>>`** if the communication is successful. Otherwise, it will display error messages.  

2. **Specific Operation Process**:  
   - First, confirm and enter the corresponding serial ports for **PSU** and **RSM**. The program will record the user's selections.  
   - Then, click the button to perform the communication test. The program will sequentially open the channels for **PSU**, **Err_Calc**, and **RSM**, and return the results for each, as shown in the following figure.

   [![COMM-test-Single-thread.png](https://i.postimg.cc/yxpC4t2D/COMM-test-Single-thread.png)](https://postimg.cc/dZCxGHsF)

```
const
  geny_comm_setting: string = '19200, n, 8, 2';
  reply_geny: string = '>>';
procedure TForm1.openbox(const Channel: TGenyChannel);
var
  s: WideString;
begin
  geny_api := CoYCIVCtrClass.Create;
  s := geny_comm_setting; // 19200
  s := geny_api.openbox(RzSpinEdit1.IntValue, Channel, s); //call API function Openbox to switch channel of RS485
  Sleep(500);
  RzMemo1.Lines.add(format('%s:  %s', [TimeToStr(now()), s]));
end;
```

   ```
   Single-thread output:
   11:27:21:  >>
   11:27:21:  >>
   11:27:22:  >>
   ```

   Multiple-thread mode is different from single-thread; the Log view shows the execution result of each thread's associated serial port, when the live process is successfully executed, the live process automatically closes and displays the band "... finished" message. Otherwise, the current process will continue to run the communication test program until the user clicks the button [Stop test] to end all the current processes; the execution time of the current process will be displayed on the status bar at the bottom left. As shown in the following figure:

   [![COMM-test.png](https://i.postimg.cc/CKSLwTz1/COMM-test.png)](https://postimg.cc/rDZL9HGX)

   ```
   11:27:53 COM port(2) return >> under thread working on Communication Test
   11:27:53 COM port(2) finished Communication Test
   ```

### Power supply unit actions

- Settings

  The settings include the selection of three phases, frequency, wire method, rated voltage, and current before an operation, as shown in the following figure.

  ![](https://i.postimg.cc/GhVJsK33/screenshot-1.png)

- Actions for PSU and RSM as follows

  1. Frequency set
     ![](https://i.postimg.cc/qMnKVzYm/freq-output.png)
```
procedure TForm1.Output_Freq(id: integer; Value: double);
var
  s: WideString;
  i: Integer;
begin
  if stoptest then
    exit;
  s := geny_api.FrequencyOut(RzSpinEdit1.IntValue, geny_comm_setting, id, Value); // call api function to set frequency 
  if not SameText(reply_geny, s) then
    s := geny_api.FrequencyOut(RzSpinEdit1.IntValue, geny_comm_setting, id, Value);

  RzMemo1.Lines.add(format('%s:  Freqency of (%d)=%8.3f Hz , %s', [TimeToStr(now()), id, Value, s]));
end;
```

     ```
     Phase section: A (220)
     Single mode:
     the power source is reset at 14:20:28
     14:20:29:  Freqency of (220)=  50.000 Hz , >>
     
     Multiple mode:
     14:21:00 COM port(2) return Source freqency set to 50.00 Hz at 220;  under thread working on Frequency Set
     14:21:00 COM port(2) finished Frequency Set
     ```

     

  2. Wire mode

     ![](https://i.postimg.cc/Kzx9gWp6/screenshot-1.png)
```
function TForm1.CtrlConnectMode(addr: integer; strMode: string; IsCapacitveLoad: boolean): boolean;
const
  PhaseStr: string = 'ÕýÏàÐò';
var
  s: string;
begin
  // For the API function call, the last parameter is fLoadL, which means inductive load: Capacitive of the load
  s := geny_api.ConnectModeCtrl(RzSpinEdit1.IntValue, geny_comm_setting, addr, PhaseStr, strMode, not IsCapacitveLoad);
  Result := SameText(reply_geny, s);
  RzMemo1.Lines.add(format('addr: %d return err: %s', [addr, s]));
  sleep(300);
end;

```
     ```
     Single mode:
     addr: 220 return err: >>
     14:24:35:  >>
     
     Multiple mode:
     14:25:01 COM port(2) return Source to be set wire connect mode to D at 220;  under thread working on Connect Mode
     14:25:01 COM port(2) finished Connect Mode
     14:25:02 COM port(2) return setup of mode is ok under thread working on Setup Mode of RSM
     14:25:02 COM port(2) finished Setup Mode of RSM
     
     
     ```

     

  3. Readings from RSM

     ![](https://i.postimg.cc/yxSS61Xs/screenshot-1.png)
```
procedure TForm1.ReadMeasuredData(portId: integer);
var
  _s: string;
  _v, _c: OleVariant;
  _settingStr: WideString;
begin
  geny_api := CoYCIVCtrClass.Create;
  _settingStr := geny_comm_setting;
  _s := geny_api.K6D_ReadWrite(portId, 0, 'D', '', '', _v, _c, _settingStr); // call API function K6D_ReadWrite
  RzMemo1.Lines.add(format('measured@%s:', [TimeToStr(now)]) + #13#10 + _s);
end;
```

     ```
     Single mode:
     14:28:03:  >>
     measured@14:28:05:
     
       U(V)    S(VA)   I(mA)   DCI(mA) P(W)    Q(Var)  COS     PHASE   UPHASE 
     A:0.04365 0.00000 2.86589 -0.1830 0.00000 0.00000 0.13232 82.3963 0.00000
     B:0.03816 0.00000 2.32129 -0.0577 0.00000 0.00000 0.20741 78.0291 277.232
     C:0.03589 0.00000 1.53890 0.01045 0.00000 0.00000 0.14072 81.9103 90.2708
     FEQ=50.001 PSUM=0.00000 QSUM=0.00000 SSUM=0.00000 COS
     
     Multiple mode:
     14:28:33 COM port(2) return  readings: 
       U(V)    S(VA)   I(mA)   DCI(mA) P(W)    Q(Var)  COS     PHASE   UPHASE 
     A:0.03966 0.00000 2.78513 -0.0624 0.00000 0.00000 0.08826 84.9363 0.00000
     B:0.03725 0.00000 2.28740 -0.0296 0.00000 0.00000 0.15698 80.9683 278.725
     C:0.03675 0.00000 1.53523 -0.0175 0.00000 0.00000 0.11253 83.5384 87.9649
     FEQ=50.001 PSUM=0.00000 QSUM=0.00000 SSUM=0.00000 COS under thread working on Readings of RSM
     14:28:33 COM port(2) finished Readings of RSM
     
     ```

     

  4. Output voltage 
     ![](https://i.postimg.cc/vDFXbSn2/screenshot-1.png)
```
//Output according to actual value
procedure TForm1.Output_Voltage(id: integer; Value: double);
var
  s: WideString;
  i: Integer;
begin
  if stoptest then
    exit;
  //s := geny_comm_setting;
  repeat
    s := geny_api.VoltageOut(RzSpinEdit1.IntValue, geny_comm_setting, id, Value, True);
    RzMemo1.Lines.add(format('%s:  U(%d)=%8.3f V , %s', [TimeToStr(now()), id, Value, s]));
  until SameText(reply_geny, s) or stoptest
   // s := geny_api.VoltageOut(RzSpinEdit1.IntValue, geny_comm_setting, id, Value, True);
end;
```
```
//Outputs as a percentage of the current level
procedure TForm1.Output_Voltage_Percentage(id: integer; Level, Value: double);
var
  s: WideString;
begin
  if stoptest then
    exit;
  s := geny_api.VoltageLeverPerOut(RzSpinEdit1.IntValue, geny_comm_setting, id, Level, Value);
  if not SameText(reply_geny, s) then
    s := geny_api.VoltageLeverPerOut(RzSpinEdit1.IntValue, geny_comm_setting, id, Level, Value);
  RzMemo1.Lines.add(format('%s: U=%8.3f U=%8.2f %%, %s', [TimeToStr(now()), Level, Value, s]));
end;
```
     ```
     single:
     14:31:24:  U(220)= 220.000 V , >>
     
     multiple:
     14:33:16 COM port(2) return Output voltage  220.000V at 220;  under thread working on Output Voltage
     14:33:16 COM port(2) finished Output Voltage
     
     ```

     

  5. Reset voltage
```
      for i := 0 to 2 do
        if RzCheckGroup1.ItemChecked[i] then
        begin
          sleep(100);
          Output_Voltage(220 + i, 0.0); // set voltage is zero
        end;
```

     ```
     single:
     14:34:22:  U(220)=   0.000 V , >>
     
     multiple:
     14:34:00 COM port(2) return Output voltage    0.000V at 220;  under thread working on Reset Voltage
     14:34:00 COM port(2) finished Reset Voltage
     
     ```

     

  6. Output current 
```
procedure TForm1.Output_Current(ComPort, id: integer; Value: double);
var
  s: WideString;
begin
  if stoptest then
    exit;
  s := geny_comm_setting;
  s := geny_api.CurrentOut(ComPort, s, id, Value, True);
  if SameText(reply_geny, s) then
    RzMemo1.Lines.add(format('%s:  I=%8.3f A , %s', [TimeToStr(now()), Value, s]))
  else
    Output_Current(ComPort, id, Value);

end;
```
```
procedure TForm1.Output_Current_Percentage(id: integer; Level, Value: double);
var
  s: WideString;
begin
  if stoptest then
    exit;
  s := geny_api.CurrentLeverPerOut(RzSpinEdit1.IntValue, geny_comm_setting, id, Level, Value);
  if not SameText(reply_geny, s) then
    s := geny_api.CurrentLeverPerOut(RzSpinEdit1.IntValue, geny_comm_setting, id, Level, Value);
  RzMemo1.Lines.add(format('%s: I=%8.4f I=%8.2f %%, %s', [TimeToStr(now()), Level, Value, s]));
end;

```
     ```
     single:
     14:38:55:  I=   5.000 A , >>
     
     multiple:
     14:39:15 COM port(2) return Output current   5.0000V at 220;  under thread working on Output Current
     14:39:15 COM port(2) finished Output Current
     
     ```

     

  7. reset current

     ```
     single:
     14:40:01:  I=   0.000 A , >>
     
     multiple:
     14:39:43 COM port(2) return Output current   0.0000V at 220;  under thread working on Reset Current
     14:39:43 COM port(2) finished Reset Current
     
     ```

     

  8. change of phase angle
```
procedure TForm1.Output_PhaseAngle(id: integer; Value: double; const RetryCount: integer);
var
  s: WideString;
begin
  if stoptest or (RetryCount > 3) then
    exit;
  if Value > 360.0 then
     value := Value -360.0;
  s := geny_comm_setting;
  s := geny_api.CosOut(RzSpinEdit1.IntValue, s, id, Value);
  RzMemo1.Lines.add(format('%s:  Phase angle(%d)=%8.3f Degree , %s', [TimeToStr(now()), id, Value, s]));
  if not SameText(reply_geny, s) then
  begin
    sleep(500);
    Application.ProcessMessages;
    Output_PhaseAngle(id, Value, RetryCount + 1);
  end;
    //s := geny_api.CosOut(RzSpinEdit1.IntValue, s, id, Value);
end;
```
     ```
     single:
     14:40:26:  Phase angle(220)=  60.000 Degree , >>
     used time was about    0.610 seconds
     
     multiple:
     14:40:56 COM port(2) return Change phase angle   60.000 degree at 220;  under thread working on Output Phase Angle
     14:40:56 COM port(2) finished Output Phase Angle
     
     ```

     

  9. Source output
     this action makes the source output voltage, current, phase angle, frequency at a time
      ![](https://i.postimg.cc/bYWChP7v/screenshot-1.png)

```
procedure TForm1.Output(ComPort, id: integer; AVolt, ACurr, AUI, AFreq: double);
var
  s: string;
begin
  s := geny_api.SignalSourceCtrl(ComPort, geny_comm_setting, id, ACurr, AVolt, AUI, AFreq, True);
  if SameText(reply_geny, s) then
    //RzMemo1.Lines.add(format('%s power source output completely', [TimeToStr(Now())]))
    RzMemo1.Lines.add(format('%s power source output at U: %g V, I: %g A, UI: %g Degree, Freq: %g Hz', [TimeToStr(Now()),AVolt ,ACurr ,AUI, AFreq]))
  else
    //RzMemo1.Lines.add(format('%s power source failed to output', [TimeToStr(Now())]));
    RzMemo1.Lines.add(format('%s power source failed to output', [TimeToStr(Now())]));
end;
```
     ```
     single:
     14:45:58 power source output at U: 220.000V, I:  5.0000A, UI: 60.00Degree, Freq: 50.0000Hz
     
     multiple:
     14:46:22 COM port(2) return Source output at 220;  under thread working on Source Output
     14:46:22 COM port(2) finished Source Output
     
     ```

     

  10. Source reset
      this action reset the source all power goes to zero
```
procedure TForm1.Output(ComPort, id: integer);
var
  s: string;
begin
  s := geny_api.SignalSourceCtrl(ComPort, geny_comm_setting, id, 0.0, 0.0, 0.0, 50, True);
  if not SameText(reply_geny, s) then
  begin
    sleep(500);
    s := geny_api.SignalSourceCtrl(ComPort, geny_comm_setting, id, 0.0, 0.0, 0.0, 50, True);
  end;

  s := geny_api.CurrentOut(ComPort, geny_comm_setting, id, 0.0, true  );

  if SameText(reply_geny, s) then
    RzMemo1.Lines.add(format('the power source is reset at %s', [TimeToStr(now())]))
  else
    RzMemo1.Lines.add(format('error on communication at %s', [s]));
end;
```
      ```
      single :
      the power source is reset at 14:49:25
      
      multiple:
      14:49:40 COM port(2) return Reset at 220;  under thread working on Clear Power
      14:49:40 COM port(2) finished Clear Power
      
      
      ```

      

  11. harmonic output

      ![](https://i.postimg.cc/hGpt6p39/screenshot-1.png) 

      ```
      single:
      15:07:43: Harmonice (General harmonices) Voltage Wave(220) outputs with times 21, amplitude 20.22%, phase angle   0.0, >>
      15:07:49: Harmonice (General harmonices) Current Wave(220) outputs with times 21, amplitude 20.22%, phase angle   0.0, >>
      15:07:54: Harmonice (Subharmonics) Current Wave(220) outputs with times 21, amplitude 20.22%, phase angle   0.0, >>
      15:08:01: Harmonice (Subharmonics) Voltage Wave(220) outputs with times 21, amplitude 20.22%, phase angle   0.0, >>
      15:08:07: Harmonice (Odd Harmonics) Voltage Wave(220) outputs with times 21, amplitude 20.22%, phase angle   0.0, >>
      15:08:11: Harmonice (Odd Harmonics) Current Wave(220) outputs with times 21, amplitude 20.22%, phase angle   0.0, >>
      15:08:18: Harmonice (Even Harmonices) Voltage Wave(220) outputs with times 21, amplitude 20.22%, phase angle   0.0, >>
      15:08:21: Harmonice (Even Harmonices) Current Wave(220) outputs with times 21, amplitude 20.22%, phase angle   0.0, >>
      
      multiple:
      15:08:50 COM port(2) return Power source output Voltage harmonic at 220;  under thread working on Setup Harmonic
      15:08:50 COM port(2) finished Setup Harmonic
      15:08:57 COM port(2) return Power source output Current harmonic at 220;  under thread working on Setup Harmonic
      15:08:57 COM port(2) finished Setup Harmonic
      
      
      ```

      

  12. harmonic reset 

      ```
      single:
      15:10:15: Harmonice Wave(220) is clear, >>
      
      multiple:
      15:09:34 COM port(2) return Power source reset harmonic at 220;  under thread working on Reset Harmonic
      15:09:34 COM port(2) finished Reset Harmonic
      ```

      

  13. Precise output for voltage
      Accuracy is up to 0.01% as follow, and the wait 15 second for power stability is MUST

      ![](https://i.postimg.cc/7Y2fsv87/screenshot-1.png) 

      ```
      single:
      15:13:08:  U(220)= 230.001 V , >>
      15:13:38:  U(220)= 230.000 V , >>
      Wait for stablility output
      15:13:58:  U(220)= 230.000 V , >>
      
      multiple:
      15:17:56 COM port(2) return Output voltage  230.000V at 220;  under thread working on Output Voltage
      15:17:56 COM port(2) finished Output Voltage
      Wait for stablility output
      15:18:13 COM port(2) return reading1: 229.9980; reading2:   0.0000; reading3:   0.0000 under thread working on Correcting Output of Voltage
      15:18:14 COM port(2) return Voltage correction:  230.001V at 220;  under thread working on Correcting Output of Voltage
      15:18:16 COM port(2) return reading1: 229.9980; reading2:   0.0000; reading3:   0.0000 under thread working on Correcting Output of Voltage
      15:18:17 COM port(2) return reading1: 229.9980; reading2:   0.0000; reading3:   0.0000 under thread working on Correcting Output of Voltage
      15:18:17 COM port(2) finished Correcting Output of Voltage
      
      ```

      

  14. precise output for current
      The high-precision output is achieved by correcting the current output, and the process takes a long time, up to about 1 minute

      ![](https://i.postimg.cc/26g2YpHv/screenshot-1.png) 

      ```
      single:
      15:19:08:  I=   5.000 A , >>
      Wait for stablility output
      open channel of power source, and read the SI
      15:19:24:  >>
      open channel of power source, and read the SI
      15:19:34:  >>
      open channel of power source, and read the SI
      15:19:45:  >>
      15:19:50: I=  100.80 %, >>
      open channel of power source, and read the SI
      15:19:53:  >>
      15:19:57: I=  100.85 %, >>
      open channel of power source, and read the SI
      15:20:00:  >>
      15:20:06: I=  100.88 %, >>
      open channel of power source, and read the SI
      15:20:09:  >>
      15:20:15: I=  100.89 %, >>
      
      multiple:
      15:22:05 COM port(2) return Output current   5.0000V at 220;  under thread working on Output Current
      15:22:05 COM port(2) finished Output Current
      Wait for stablility output
      15:22:22 COM port(2) return reading1:   4.9923; reading2:   0.0000; reading3:   0.0000 under thread working on Correcting Output of Current
      15:22:22 COM port(2) return Communication channel 2 has been opened under thread working on Correcting Output of Current
      15:22:22 COM port(2) return SI = 100.6854 under thread working on Correcting Output of Current
      15:22:26 COM port(2) return Current correction: 100.6087% at 220;  under thread working on Correcting Output of Current
      15:22:27 COM port(2) return reading1:   4.9923; reading2:   0.0000; reading3:   0.0000 under thread working on Correcting Output of Current
      15:22:29 COM port(2) return reading1:   4.9885; reading2:   0.0000; reading3:   0.0000 under thread working on Correcting Output of Current
      15:22:30 COM port(2) return Communication channel 2 has been opened under thread working on Correcting Output of Current
      15:22:30 COM port(2) return SI = 100.6100 under thread working on Correcting Output of Current
      15:22:34 COM port(2) return Current correction: 100.7235% at 220;  under thread working on Correcting Output of Current
      15:22:34 COM port(2) return reading1:   4.9884; reading2:   0.0000; reading3:   0.0000 under thread working on Correcting Output of Current
      15:22:34 COM port(2) return waiting... under thread working on Correcting Output of Current
      15:22:37 COM port(2) return reading1:   4.9925; reading2:   0.0000; reading3:   0.0000 under thread working on Correcting Output of Current
      15:22:38 COM port(2) return Communication channel 2 has been opened under thread working on Correcting Output of Current
      15:22:38 COM port(2) return SI = 100.7200 under thread working on Correcting Output of Current
      15:22:41 COM port(2) return Current correction: 100.7987% at 220;  under thread working on Correcting Output of Current
      15:22:42 COM port(2) return reading1:   4.9942; reading2:   0.0000; reading3:   0.0000 under thread working on Correcting Output of Current
      15:22:42 COM port(2) return waiting... under thread working on Correcting Output of Current
      15:22:45 COM port(2) return reading1:   4.9982; reading2:   0.0000; reading3:   0.0000 under thread working on Correcting Output of Current
      15:22:45 COM port(2) return Communication channel 2 has been opened under thread working on Correcting Output of Current
      15:22:46 COM port(2) return SI = 100.8000 under thread working on Correcting Output of Current
      15:22:49 COM port(2) return Current correction: 100.8171% at 220;  under thread working on Correcting Output of Current
      15:22:50 COM port(2) return reading1:   4.9978; reading2:   0.0000; reading3:   0.0000 under thread working on Correcting Output of Current
      15:22:50 COM port(2) return waiting... under thread working on Correcting Output of Current
      15:22:53 COM port(2) return reading1:   4.9981; reading2:   0.0000; reading3:   0.0000 under thread working on Correcting Output of Current
      15:22:53 COM port(2) return Communication channel 2 has been opened under thread working on Correcting Output of Current
      15:22:54 COM port(2) return SI = 100.8200 under thread working on Correcting Output of Current
      15:22:57 COM port(2) return Current correction: 100.8360% at 220;  under thread working on Correcting Output of Current
      15:22:58 COM port(2) return reading1:   4.9987; reading2:   0.0000; reading3:   0.0000 under thread working on Correcting Output of Current
      15:22:58 COM port(2) return waiting... under thread working on Correcting Output of Current
      15:23:01 COM port(2) return reading1:   4.9993; reading2:   0.0000; reading3:   0.0000 under thread working on Correcting Output of Current
      15:23:01 COM port(2) return Communication channel 2 has been opened under thread working on Correcting Output of Current
      15:23:02 COM port(2) return SI = 100.8400 under thread working on Correcting Output of Current
      15:23:05 COM port(2) return reading1:   4.9998; reading2:   0.0000; reading3:   0.0000 under thread working on Correcting Output of Current
      15:23:05 COM port(2) return waiting... under thread working on Correcting Output of Current
      15:23:05 COM port(2) return waiting... under thread working on Correcting Output of Current
      15:23:05 COM port(2) finished Correcting Output of Current
      
      ```

      

  15. superposition of harmonic

      The harmonic superposition function of the TYPE-D test bench can superimpose up to 20th harmonics on the fundamental wave, and the parameters that can be set include amplitude and phase can be injected into the voltage source and the current source respectively, as shown in the following figure:

      ![](https://i.postimg.cc/yxPnjVQy/screenshot-1.png)

      ```
      Single mode:
      13:59:32: Harmonic(multiple) of Voltage (220) output returns >>
      13:59:38: Harmonic(multiple) of Current (220) output returns >>
      
      
      ```

      

  16. Custom output for Ip3w mode

      This is a special power control function for 1-wire 3-phase meter testing, implemented by a three-phase power source, which is a custom function, and can be selected for #1 or #2 current loop to achieve power output, as shown in the following figure:

      ![https://i.postimg.cc/3wzGvdhD/screenshot-1.png](https://i.postimg.cc/3wzGvdhD/screenshot-1.png)

      ```
      Single mode:
      14:06:56:  U(220)= 115.000 V , >>
      14:06:57:  U(221)= 115.000 V , >>
      14:07:03 Uab angle changed to : 180.0000
      14:07:05 Uac changed to 120.0000
      14:07:06:  I=   5.000 A , >>
      14:07:06:  Phase angle(220)=   0.000 Degree , >>
      14:07:07:  Phase angle(221)= 180.000 Degree , >>
      
      Multiple mode:
      14:12:31 COM port(2) return Output voltage  115.000V at 220; Output voltage  115.000V at 221; Output current   5.0000V at 220; Change phase angle    0.000 degree at 220; Change phase angle  180.000 degree at 221;  under thread working on Output for 1P3W
      14:12:31 COM port(2) finished Output for 1P3W
      
      ```

      ![](https://i.postimg.cc/qMzHqRmT/screenshot-1.png)

### Error calculation unit actions

- Settings for pulsing test as follow: 

  1. LED pulses by scanning head

  2. Constant number of meter under test

  3. High frequency constant number of Refence standard meter

  4. Input channel number for scanning head , default number is 1

  5. Meter position number on the rack for readings

     ![](https://i.postimg.cc/NGpq4TyT/screenshot-1.png)

- Actions for error calculation unit(s) on the rack

  1. start the pulsing test on the rack

     

     ```
     single mode:
     pulsing test ready->>>
     
     multiple mode:
     14:34:08 COM port(2) return Pulsing test is ready under thread working on Pulsing Test
     14:34:08 COM port(2) finished Pulsing Test
     ```

     

  2. read the error data from the rack,  for example:  position 2 is meter under test

     ```
     single mode:
     out1: 1,p0  f1   
     out2: 2,a7-0.0644 
     out3: 3,p0  f3   
     out4: 4,p0  f4   
     out5: 5,p0  f5   
     out6: 6,p0  f6  
      
     multiple mode:
     14:42:13 COM port(2) return Reaings: #1: 1,p0  f1   , #2: 2,a1-0.0640, #3: 3,p0  f3   , #4: 4,p0  f4   , #5: 5,p0  f5   , #6: 6,p0  f6   ,  under thread working on Readings of Pulsing Test
     14:42:13 COM port(2) finished Readings of Pulsing Test
     ```

     *To explain for readings "2,a7-0.0644",* 

     *"2" : position number*

     *"a7" :  the 7th readings on LED*

     *"-0.0644":  relative error in percentage is -0.0644%*

     

  3. No-load test / Starting test

     ![](https://i.postimg.cc/ncdxHWqC/screenshot-1.png)

     ```
     Creeping Test 199 ok->>>
     ```

     

  4. Pulsing test for meter internal clock, time reference is required for test bench
     Input the frequency of clock to be test, and the input channel number should be 7 for error calculation unit as follow

     ![](https://i.postimg.cc/R0tB0MzX/screenshot-1.png)

  5. auto configuration for test position sequence on rack

     ![](https://i.postimg.cc/pds6x4mq/screenshot-1.png)

  6. pulsing test for high frequency pulsing input
     This function is required when the input pulse frequency is high and the number of pulses exceeds 20,000 entering the error meter. First enter the number of pulses, the program will automatically divide the frequency to convert an actual number of pulses, sent to the error meter unit, as shown in the following figure：
     ![](https://i.postimg.cc/NjVHSpMH/screenshot-1.png)

     ```
     single mode：
     calculated standard impulses is 500000000, pulsing test ready->>>
     
     ```

     

  7. Dial test / MD test
     First,  user input the duration time for dial test, and click the [Start] button to start the dial test, and the pulsing error in percentage will be shown after test as follow screenshot

     ![](https://i.postimg.cc/59SnMDDv/screenshot-1.png)

     ```
     Dail test starts->>>
     Dail test reading stop at 15:09:37
     Error calculator stop -> >>
     
     ```

     

  8. 