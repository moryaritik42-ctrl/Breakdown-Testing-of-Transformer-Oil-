### Procedure: Breakdown Testing of Transformer Oil using a Virtual Sphere Gap

#### 1. Apparatus Inspection & Setup
1. Launch the **Simulation** module and inspect the 3D high-voltage test bench using the camera presets (*Overview*, *Sphere Gap*, *Oil Cell*, *HV Supply*, *3D Meter*).
2. Verify the transparent borosilicate oil test cell, immersed spherical electrodes, micrometer gap adjuster, 0–100 kV AC HV supply, digital voltmeter, and Emergency Stop button.

#### 2. Configuring Test Parameters
3. **Select Oil Sample Condition:** Choose *New / Dry Filtered Oil*, *In-Service Aged Oil*, or *Moisture-Contaminated Oil* from the *Controls* panel.
4. **Set Sphere Gap Distance ($d$):** Adjust the gap slider to **2.50 mm** (IEC 60156 standard) and observe the 3D micrometer screw and sphere move in real time.
5. **Select Electrode Diameter ($D$):** Choose **12.5 mm** (or compare 20.0 mm / 25.0 mm).
6. **Set Voltage Ramp Rate:** Select **2.0 kV/s** (standard IEC 60156 rate).

#### 3. Conducting the Breakdown Test (6-Trial IEC 60156 Sequence)
7. Click **START** on the High-Voltage Test Console. Observe the variac knob rotate, the 50 Hz AC waveform expand on the oscilloscope, and the digital voltmeter climb steadily.
8. When the electric field reaches the oil's breakdown threshold, an electric arc bridges the sphere gap, gas bubbles rise through the oil, and the HV breaker trips automatically while latching the peak Breakdown Voltage ($V_{\text{bd}}$).
9. Click **RESET** to clear the trip state and repeat Steps 7–8 for **6 consecutive trials** (monitoring the *IEC 60156 6-Trial Sequence* indicator).
10. Use **STOP** to pause mid-ramp or **EMERGENCY STOP** (on the console or 3D bench) for immediate safety shutdown.

#### 4. Observation & Calculation
11. Open the **Data & Table** tab inside the Simulation section to review all logged trials, Mean BDV ($V_{\text{mean}}$), Mean Dielectric Strength ($E_{\text{bd}}$), and Standard Deviation.

$$V_{\text{mean}} = \frac{1}{6} \sum_{i=1}^{6} V_{\text{bd}, i}, \qquad E_{\text{bd}} = \frac{V_{\text{mean}}}{d}$$

12. Click **Download CSV** to export the recorded data table, then repeat the experiment for *Aged* and *Moisture-Contaminated* oil samples to compare their dielectric performance.

#### 5. Precautions
- Ensure chassis grounding and HV safety interlocks are active before energizing.
- Never alter sphere gap spacing or oil sample while high voltage is applied.
- Allow trapped air bubbles to settle before starting a physical oil test, and keep sphere surfaces clean and polished.
