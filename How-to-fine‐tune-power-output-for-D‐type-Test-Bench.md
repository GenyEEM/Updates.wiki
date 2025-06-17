
# Fine-Tuning Power Output for D-Type Test Bench

This guide outlines the steps to fine-tune the power output of a D-Type test bench. Fine-tuning enhances the accuracy of power output, ensuring that the indicated error remains within 0.05% or better.

---

## Fine-Tuning the Power Source

### When to Fine-Tune
Fine-tuning is required in the following scenarios:
- The first-time use of the test bench.
- Changes in load conditions, such as switching from full load to half load.

### Fine-Tuning Process

1. **Enable Fine-Tune Output in System Settings**:
   - Navigate to the system settings menu and open the "Standard Meter Settings" page.
   - Check the `Fine-Tune Output` checkbox and set the power source stabilization time to at least 10 seconds.
     
![image](https://github.com/user-attachments/assets/68acac17-e7d4-46fc-89c9-5516c2029e95)


2. **Set Up a Fine-Tuning Test Plan**:
   - Create a test plan that includes fine-tuned output. For instance, use the `1P2W Single Active` test plan for single-phase testing.
   - Check the `Output with Fine-Tuning` checkbox.

    ![image](https://github.com/user-attachments/assets/b0f15431-da55-4f56-b8d2-b1661d164b41)

   - Define the test points according to your requirements.

    ![image](https://github.com/user-attachments/assets/01a0eb56-8962-4e70-a7a7-74bc8f6cdbd5)

3. **Register the Meter**:
   - Input the meter number and complete the registration process.
   - Ensure the power source is connected to a real load during the fine-tuning process, as the adjustments are load-dependent.

4. **Perform the Test with Automatic Fine-Tuning**:
   - Start the test. Each test point will automatically trigger the fine-tuning process.
   - A dialog box (`Dialog of Fine-Tune`) will appear, and the program will adjust the power source output until it meets the specified error limit displayed in the top-left corner of the dialog. Adjust this limit as needed based on the standard meter's accuracy class.
     ![image](https://github.com/user-attachments/assets/ba6f176d-0e42-4ef1-8048-202ed514b41f)
     ![image](https://github.com/user-attachments/assets/c56c0430-4ea1-4d9b-9dda-c221380b9e87)

5. **Save Fine-Tuning Coefficients**:
   - Once the fine-tuning process is complete, the coefficients for each load point are saved automatically for future use.

---

## Power Source Output with Fine-Tuning Parameters

If you need to output power with the fine-tuning parameters applied in subsequent tests:
1. Go to the system settings and **uncheck** the `Fine-Tune Output` checkbox in the "Standard Meter Settings" page.
2. Follow the same steps as above. The fine-tune dialog will not appear, but the saved fine-tuning parameters will be applied automatically.

By following these steps, the power source's indicated error can be maintained within the specified limits.

---