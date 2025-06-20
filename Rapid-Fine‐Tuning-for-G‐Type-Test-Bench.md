### Fine-Tuning Power Output for G-Type Test Bench

The fine-tuning process for the **G-Type Test Bench** is similar to that of the D-Type Test Bench, but with some key differences that make it faster and more efficient. This guide provides step-by-step instructions for fine-tuning power output using **MeterTest.exe**.

---

#### Key Differences Between G-Type and D-Type Test Benches
- **Load Points**: Unlike the D-Type Test Bench, which requires multiple load points, the G-Type Test Bench only needs one load point for fine-tuning.
- **Efficiency**: The fine-tuning process for the G-Type Test Bench is significantly faster due to its simplified setup.

---

#### Steps to Fine-Tune Power Output for G-Type Test Bench

1. **Enable Fine-Tuning in System Settings**:
   - Open the **Standard Meter Settings** page in the system settings.
   - Check the `Fine Tune Output` checkbox and set the power source stabilization time to at least 10 seconds.

2. **Set Up a Test Plan**:
   - Create a test plan that includes the single load point required for the G-Type Test Bench.
   - Check the `Output with Fine-Tuning` checkbox to enable automatic adjustments during testing.

3. **Register the Meter**:
   - Input the meter number and complete the registration process.
   - Ensure the power source is connected to a real load during the correction process.

4. **Perform the Test**:
   - Start the test. The system will automatically adjust the power source output to meet the specified error limits.
   - Monitor the adjustment process through the fine-tune dialog box.

5. **Save Correction Coefficients**:
   - Once the fine-tuning is complete, the correction coefficients are saved automatically for future use.

---

#### Advantages of G-Type Fine-Tuning
- **Simplified Process**: With only one load point required, the setup is quick and straightforward.
- **Improved Efficiency**: The reduced number of adjustments results in a faster fine-tuning process.
- **High Accuracy**: The G-Type Test Bench maintains the same level of precision as the D-Type Test Bench.

