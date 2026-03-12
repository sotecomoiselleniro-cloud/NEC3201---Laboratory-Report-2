# 📚 Communications Lab: Experiments 9 – 14
**Course:** Communications 2 Laboratory  
**Status:** Compilation Complete  

---

## 📂 Experiment Markers
*Click an experiment to expand the laboratory report summary.*

<details>
<summary><b>📍 EXP 9: Frequency Modulation</b></summary>

### 1. Introduction
Frequency Modulation (FM) is a method of encoding information on a carrier wave by varying its instantaneous frequency in accordance with the amplitude of the input modulating signal. Unlike Amplitude Modulation (AM), where the signal power varies, the amplitude of an FM signal remains constant, making it significantly more resilient to atmospheric noise and signal fading. This experiment explores the fundamental relationship between the message voltage and the resulting frequency deviation, providing a practical look at how analog information is translated into the frequency domain for robust telecommunication.

### 2. Equipment Requirements
* **Emona Telecoms-Trainer 101** (plus power jack)
* **Dual Channel 20MHz Oscilloscope**
* **2x Emona Telecoms-Trainer 101 Oscilloscope Leads**
* **Assorted Emona Telecoms-Trainer 101 Patch Leads**

---

### 3. Procedures

#### **Part A: Frequency Modulating a Squarewave**
This section demonstrates how a digital-style signal (squarewave) shifts the carrier frequency between two distinct states.

1. Connect the **Master Signals** 100kHz standard sine wave to the Oscilloscope to calibrate the timebase.
2. Use the **VCO (Voltage Controlled Oscillator)** module on the Emona Trainer to act as the FM modulator.
3. Patch a low-frequency **Squarewave** from the Master Signals to the VCO’s frequency control input.
4. Adjust the VCO gain to observe the "frequency shift" on the oscilloscope; the carrier should "bunch up" (higher freq) and "spread out" (lower freq) following the squarewave's edges.

> ![bef31f62-847e-4558-b773-83740c42d08c](https://github.com/user-attachments/assets/6c890d5e-f407-4d59-ac42-a87dcc35a4a5)

---

#### **Part B: Generating an FM Signal Using Speech**
This procedure uses a complex, real-world analog signal (voice) to modulate the carrier.

1. Connect a microphone or the **Speech** module output to the input of the **Buffer Amplifier**.
2. Patch the amplified speech signal into the VCO frequency control input.
3. Set the oscilloscope to trigger on the speech peaks.
4. Observe the dynamic frequency variations of the carrier as you speak into the module, noting how the density of the waves changes with voice volume and pitch.

> https://github.com/user-attachments/assets/b2567ed1-c6d8-448c-8ec4-3bf9deb507a5

---

#### **Part C: Considering the Spectral Composition of FM Signals**
This section focuses on the bandwidth and the sidebands created during the modulation process.

1. Set the modulating signal to a standard **2kHz Sine Wave**.
2. Increase the amplitude of the sine wave while observing the FM signal in the frequency domain (or observing the change in cycle density).
3. Note how increasing the message amplitude increases the frequency deviation ($\Delta f$).
4. Observe that, unlike AM, FM creates multiple pairs of sidebands, the number of which depends on the modulation index.

> ![b3fa8eab-aaa0-4766-984b-ee69a527bfe0](https://github.com/user-attachments/assets/07d38340-f8a9-4793-b150-c23713b9975b)

---

### 4. Summary, Results, and Learnings

#### **Summary & Results**
* **Observations:**
    * **Squarewave Modulation:** Produced "Frequency Shift Keying" (FSK) characteristics, where the carrier frequency jumped between two distinct frequencies corresponding to the logic levels of the squarewave.
    * **Speech Modulation:** Demonstrated real-time frequency deviation, where the density of the carrier wave visually tracked the dynamic changes in voice amplitude and frequency.
* **Result:** Successfully generated FM signals and observed the visual manifestations of frequency deviation on the oscilloscope.

#### **Key Learnings**
* **Carrier vs. Information:** I learned that in FM, the information is contained entirely within the frequency variations, while the amplitude of the carrier remains constant. This is a critical distinction from AM, which explains FM’s superior noise immunity.
* **Modulation Index ($\beta$):** I gained a deeper understanding of how the modulation index dictates the bandwidth of the FM signal; a higher amplitude of the modulating signal leads to a higher $\beta$, thereby spreading the signal spectrum.
* **Practical Application:** Working with the Emona trainer highlighted the importance of matching the VCO gain to the input signal to prevent over-modulation or signal distortion.
* **Bandwidth Requirements:** I realized that FM signals are more complex than AM signals because they produce multiple sidebands, necessitating wider channel bandwidths for high-fidelity transmissions.
</details>

<details>
<summary><b>📍 EXP 10: FM Demodulation</b></summary>

### 1. Introduction
FM Demodulation is the essential process of recovering the original information signal from a frequency-modulated carrier. While FM provides excellent noise immunity during transmission, the receiver must employ a frequency-to-voltage converter to extract the intelligence. This experiment explores the implementation of a zero-crossing detector as a method for FM demodulation, demonstrating how frequency shifts can be mapped back into amplitude variations for signal reconstruction.

### 2. Equipment Requirements
* **Emona Telecoms-Trainer 101** (plus power jack)
* **Dual Channel 20MHz Oscilloscope**
* **2x Emona Telecoms-Trainer 101 Oscilloscope Leads**
* **Assorted Emona Telecoms-Trainer 101 Patch Leads**
* **1x Set of Headphones (Stereo)**

---

### 3. Procedures

#### **Part A: Setting up the FM modulator**
1. Configure the **VCO** on the Emona trainer to generate a carrier frequency.
2. Connect a master signal (sine wave) to the frequency control input.
3. Observe the frequency deviation on the oscilloscope to ensure the FM carrier is stable.

>![3f4be575-0694-4e87-844f-2ccf7b0405a2](https://github.com/user-attachments/assets/9bfb19ff-7919-4103-bb5e-87a534fbe776)

---

#### **Part B: Setting up the zero-crossing detector**
1. Patch the FM signal into the input of the **Zero-Crossing Detector** module.
2. Adjust the threshold level to ensure the circuit triggers exactly at the zero-crossing point of the waveform.
3. Observe the resulting pulse-width modulated signal on the secondary channel of the oscilloscope.

>![fa9519f2-8813-4773-bc41-bfd207f090de](https://github.com/user-attachments/assets/158e153a-bb13-4dca-8ec4-b25fdb91469a)

---

#### **Part C: Investigating the operation of the zero-crossing detector**
1. Vary the frequency of the input carrier and observe how the pulse width produced by the detector changes.
2. Note the relationship between the input frequency and the average voltage of the pulse train.

>![42bcb5b6-2e17-44bf-9235-811c72abf995](https://github.com/user-attachments/assets/4ecfdb5b-34ca-4fc0-b918-cffe83d3e134)

---

#### **Part D: Transmitting and recovering a sinewave using FM**
1. Modulate the FM carrier with a 1kHz sine wave.
2. Pass the zero-crossing detector output through a **Low-Pass Filter (LPF)** to extract the baseband signal.
3. Use the oscilloscope to compare the original 1kHz sine wave with the recovered output.

>![7fafbcbe-5c54-496b-8943-f43b5afa11a5](https://github.com/user-attachments/assets/8e8be64d-d3b0-4bf5-a8f5-9dfdd748d89a)

---

#### **Part E: Transmitting and recovering speech using FM**
1. Replace the sine wave input with a speech source (or audio generator).
2. Monitor the recovered audio signal via the **Stereo Headphones**.
3. Listen for audio fidelity and distortion; adjust the LPF cutoff frequency if necessary to improve clarity.

>![bcc409a0-94fc-48f0-8072-f02ee27f9402](https://github.com/user-attachments/assets/3cf6486f-9dfe-4df0-8f45-07073e7eba77)

---

### 4. Summary, Results, and Learnings

#### **Summary & Results**
* **Observations:**
*   * The zero-crossing detector successfully transformed frequency variations into a pulse-width modulated (PWM) signal.
    * The Low-Pass Filter acted as a frequency-to-voltage converter, successfully smoothing the pulses into the original message signal.
* **Result:** Successfully recovered both a controlled sine wave and a complex speech signal with acceptable fidelity.

#### **Key Learnings**
* **Zero-Crossing Logic:** I learned that the zero-crossing detector is a highly effective way to convert frequency information into time-duration information (pulse width).
* **Filtering:** I realized that the Low-Pass Filter is a critical final stage in FM demodulation; without it, the pulse-width information remains raw and unusable as an analog signal.
* **Audio Fidelity:** Using the headphones allowed me to hear the effect of different modulation indices and filter settings on audio quality, reinforcing the theoretical link between bandwidth and signal clarity.
</details>

<details>
<summary><b>📍 EXP 11: Sampling and Reconstruction</b></summary>

### 1. Introduction
The Sampling and Reconstruction experiment demonstrates the practical application of the Nyquist-Shannon Sampling Theorem. In digital communications, continuous-time signals must be converted into discrete-time representations to be processed or transmitted. This process involves sampling the analog waveform at regular intervals and then reconstructing the original signal using a Low-Pass Filter. This experiment highlights the relationship between sampling frequency ($f_s$), signal frequency ($f_m$), and the phenomenon of aliasing, which occurs when the sampling rate falls below the Nyquist criterion.

### 2. Equipment Requirements
* **Emona Telecoms-Trainer 101** (plus power jack)
* **Dual Channel 20MHz Oscilloscope**
* **2x Emona Telecoms-Trainer 101 Oscilloscope Leads**
* **Assorted Emona Telecoms-Trainer 101 Patch Leads**

---

### 3. Procedures

#### **Part A: Sampling a simple message**
1. Generate a low-frequency sine wave using the **Master Signals** module.
2. Patch this signal into the **Sampling** module input.
3. Apply a pulse train (sampling clock) to the sampling module trigger.
4. Observe the PAM (Pulse Amplitude Modulation) output on the oscilloscope.

Part A First Part
> ![e3bbb556-a32a-4975-922d-22031e8292db](https://github.com/user-attachments/assets/0a4bd226-9b87-47f6-85aa-ffb5bfa5f71d)
> ![ee5d5898-db43-4b35-8d79-dd03a9bf2364](https://github.com/user-attachments/assets/0f6e09d8-1ba8-4d1b-ac84-1b8478c842ff)
Part A Second Part
> ![74e4328d-90dd-4fe1-81a5-87cfbfbf0e72](https://github.com/user-attachments/assets/2b45b317-8f96-4c9b-98dc-ee0e8392469e)
> ![c29804f3-2b82-4f0f-926c-f88b07e1cfc3](https://github.com/user-attachments/assets/ff0516bc-fa27-4504-a648-01de58c9b259)

---

#### **Part B: Sampling Speech**
1. Replace the sine wave with the **Speech** module output.
2. Observe how the sampling process creates pulses of varying heights that track the rapid fluctuations of the human voice.

> https://github.com/user-attachments/assets/b1559e23-4a07-4215-bacf-2c8cb551d598

---

#### **Part C: Reconstructing a sampled message**
1. Take the output from the sampler and route it through a **Low-Pass Filter (LPF)**.
2. Adjust the filter cutoff frequency to eliminate the sampling frequency components.
3. Compare the reconstructed output on the oscilloscope with the original input to check for signal integrity.

> ![d69de4a3-0914-4555-8174-bb87c3f8b468](https://github.com/user-attachments/assets/a649c0a6-173a-4f7a-92c1-9f0cafb6360f)
> ![7975fd8a-1f4f-4c37-a547-59fcc4b25f57](https://github.com/user-attachments/assets/ebcc6a35-39d1-46b3-a422-b319e6c1f22c)

---

#### **Part D: Aliasing**
1. Gradually decrease the sampling clock frequency below $2 \times f_{signal}$.
2. Observe the "aliasing" effect on the oscilloscope, where the reconstructed signal appears as a lower-frequency interference pattern rather than the original message.

> ![30319d4c-ff0d-4c0b-aa46-c7662cedb99e](https://github.com/user-attachments/assets/3df3d23a-8c4f-4d18-b105-d596558929c6)
> ![fd6f8fe3-602a-4f5c-a07c-f594f09cf87a](https://github.com/user-attachments/assets/86854844-c6a5-4895-9c34-a193ab3a59aa)

---

### 4. Summary, Results, and Learnings

#### **Summary & Results**
* **Observations:**
*   * **Sampling:** Successfully captured the instantaneous amplitude of signals into a series of discrete pulses.
    * **Aliasing:** Observed that when the sampling frequency drops below the Nyquist rate ($f_s < 2f_m$), the output signal becomes distorted and inaccurate.
* **Result:** Successfully reconstructed original signals and identified the critical threshold for sampling frequency.

#### **Key Learnings**
* **Nyquist-Shannon Theorem:** I confirmed that the sampling rate must be at least twice the maximum frequency component of the signal ($f_s \ge 2f_m$) to ensure perfect reconstruction.
* **Filter Utility:** I realized the Low-Pass Filter is vital to remove "staircase" noise and harmonic distortion introduced during the sampling process.
* **Aliasing Awareness:** I learned that aliasing is a significant practical risk in digital systems; it essentially "folds" higher frequencies into the baseband, creating irreversible data errors.
</details>

<details>
<summary><b>📍 EXP 12: PCM Encoding</b></summary>

### 1. Introduction
Pulse Code Modulation (PCM) is a fundamental method used to digitally represent sampled analog signals. Unlike standard sampling, which preserves amplitude in pulses (PAM), PCM converts the sampled amplitudes into a series of binary digital codes. This process involves three primary stages: sampling, quantizing (rounding the signal to the nearest discrete level), and encoding (representing levels as binary). By transforming signals into digital format, PCM provides high immunity to noise and enables error correction, serving as the backbone for modern digital telecommunications.

### 2. Equipment Requirements
* **Emona Telecoms-Trainer 101** (plus power jack)
* **Dual Channel 20MHz Oscilloscope**
* **2x Emona Telecoms-Trainer 101 Oscilloscope Leads**
* **Assorted Emona Telecoms-Trainer 101 Patch Leads**

---

### 3. Procedures

#### **Part A: An introduction to PCM encoding using a static DC voltage**
1. Set the input to a fixed DC voltage using the **Variable DC** module.
2. Patch this signal to the **PCM Encoder** input.
3. Observe the binary output (parallel or serial) on the oscilloscope.
4. Confirm that the binary output remains constant for a steady DC level.

>![9e393fa8-d27b-49cc-b015-95758c1850f5](https://github.com/user-attachments/assets/b3d9085a-f3a9-4578-b3ed-8c942b30e60e)
>![9e89e707-af0e-46e4-abc9-a4393f317120](https://github.com/user-attachments/assets/7dee0e77-f438-4ec0-9e6c-0ccc355c5174)
>![b67e0f67-03d5-40ff-a9d1-62eb33643620](https://github.com/user-attachments/assets/912c11b6-b22b-41b2-a157-2c3f3fb03f9c)

---
#### **Part B: PCM encoding of a variable DC voltage**
1. Use the **Variable DC** module to slowly change the input voltage level.
2. Observe how the binary word changes step-by-step as the voltage increases or decreases.
3. Note the mapping between specific voltage ranges and their corresponding binary codes.

>![5bb0171a-4846-4744-8f38-38acfc6c4c06](https://github.com/user-attachments/assets/06f888b8-ea8b-4bbc-97d9-d305be81454b)
>![bf88b664-f59a-42d7-993a-be39c351ce9b](https://github.com/user-attachments/assets/ec5422f6-1999-4119-aa2a-0a0a6720b052)

---

#### **Part C: Quantisation**
1. Observe the "staircase" output from the quantizer before the final binary conversion.
2. Adjust the number of quantization levels (if possible on the trainer) to see the difference between coarse and fine quantization.
3. Observe how rounding errors create "quantization noise."

> https://github.com/user-attachments/assets/a5a5b39c-113e-4d5f-9faf-bebf65846ab5
---

#### **Part D: PCM encoding of continuously changing voltages**
1. Connect a low-frequency sine wave to the PCM Encoder.
2. Observe the resulting bitstream on the oscilloscope.
3. Note how the binary code rapidly switches to reflect the slope of the sine wave.

>![95e5a7f7-125f-423c-9f85-49825327e949](https://github.com/user-attachments/assets/d179e91f-be10-4107-88ed-164942d0f7f1)

---

### 4. Summary, Results, and Learnings

#### **Summary & Results**
* **Observations:**
*   * **Encoding:** Confirmed that the PCM encoder outputs a discrete binary word for every sampled amplitude.
    * **Quantization:** Identified the "staircase" effect inherent in the quantization process, noting that lower bit-depths increase quantization noise.
* **Result:** Successfully converted analog DC levels and sine waves into digital bitstreams, verifying the logic of the quantization and encoding stages.

#### **Key Learnings**
* **Quantization Noise:** I learned that quantization is an irreversible process; because it maps a continuous signal to discrete levels, it inherently introduces "noise" (rounding errors) that cannot be removed by filtering.
* **Binary Representation:** I gained a clear understanding of how signal amplitude is translated into binary format, forming the basis for all digital signal processing.
* **Bit Depth Trade-off:** I realized that higher bit resolution (more quantization levels) provides better accuracy but requires a higher transmission bandwidth to handle the increased data rate.
</details>

<details>
<summary><b>📍 EXP 13: PCM Decoding</b></summary>

### 1. Introduction
PCM Decoding is the inverse process of encoding, where a received digital bitstream is converted back into a continuous-time analog signal. This procedure involves receiving binary data, performing digital-to-analog conversion (DAC), and applying low-pass filtering to eliminate the high-frequency components introduced by the quantization process. This experiment highlights the restoration of signals—ranging from simple DC levels to complex speech—and explores how the reconstruction filter smooths the "staircase" approximation into a coherent analog output.

### 2. Equipment Requirements
* **Emona Telecoms-Trainer 101** (plus power jack)
* **Dual Channel 20MHz Oscilloscope**
* **2x Emona Telecoms-Trainer 101 Oscilloscope Leads**
* **Assorted Emona Telecoms-Trainer 101 Patch Leads**
* **1x Set of Headphones (Stereo)**

---

### 3. Procedures

#### **Part A: Setting up the PCM encoder**
1. Connect a message source to the **PCM Encoder** input.
2. Ensure the sampling clock and quantization levels are correctly set to generate a valid serial bitstream.

><img width="946" height="712" alt="Part A" src="https://github.com/user-attachments/assets/e9edf29e-1b70-42fc-bf2b-8946bfd84e86" />

---

#### **Part B: Decoding the PCM data**
1. Route the serial PCM bitstream from the encoder directly to the **PCM Decoder** module.
2. Observe the decoder's DAC output on the oscilloscope, noting the characteristic "staircase" signal.

><img width="946" height="711" alt="Part B no 16" src="https://github.com/user-attachments/assets/c1393dc4-e17b-4581-bf14-2c85f2f4ad37" />
><img width="946" height="712" alt="Part B no 25" src="https://github.com/user-attachments/assets/9524ffa0-56dd-4de8-8ce1-ec7319ae7d5a" />

---

#### **Part C: Encoding and decoding speech**
1. Input a speech signal into the encoder.
2. Observe the digitized speech data in the serial bitstream.
3. Pass the signal through the decoder and listen to the output using the **Stereo Headphones**.
4. Evaluate the audio quality compared to the original input.

><img width="946" height="708" alt="Part C (no speech)" src="https://github.com/user-attachments/assets/046cc62d-ddfb-4a8b-8438-f3e06e481c58" />

---

#### **Part D: Recovering the message**
1. Patch the "staircase" output from the decoder into a **Low-Pass Filter (LPF)**.
2. Gradually adjust the LPF cutoff frequency to smooth the signal.
3. Observe the transition from the discrete-step output to a reconstructed analog waveform.

><img width="946" height="706" alt="Part D" src="https://github.com/user-attachments/assets/95843255-d5a0-4429-a1c2-521b96a6450b" />

---

### 4. Summary, Results, and Learnings

#### **Summary & Results**
* **Observations:**
*   * **Staircase Output:** Observed that the DAC output is inherently a step-function representation of the original signal.
    * **Filtering:** Confirmed that the Low-Pass Filter is the critical component for eliminating quantization harmonics and recovering the original signal shape.
* **Result:** Successfully reconstructed both static DC levels and dynamic speech signals from PCM-encoded data.

#### **Key Learnings**
* **DAC Functionality:** I learned that a Digital-to-Analog Converter (DAC) is essentially a sample-and-hold circuit that generates voltage steps based on binary input values.
* **Reconstruction Filter Significance:** I realized that the "staircase" signal is not the final result; the LPF is mandatory to convert discrete steps into a smooth, continuous analog signal.
* **PCM Pipeline:** I now understand the full end-to-end process: Sampling $\rightarrow$ Quantizing $\rightarrow$ Encoding $\rightarrow$ Decoding $\rightarrow$ Smoothing. This is the fundamental cycle for high-quality digital audio transmission.
</details>
---

<details>
<summary><b>📍 EXP 14: Bandwidth Limiting and Restoring Digital Signals</b></summary>

### 1. Introduction
In real-world communication systems, signal transmission paths (such as copper wires or fiber optics) possess finite bandwidth, which inevitably acts as a low-pass filter on transmitted data. Bandwidth limiting causes signal dispersion, leading to Inter-Symbol Interference (ISI) and the rounding of pulse edges, which can result in bit errors. This experiment explores how these limitations affect digital signals—specifically PCM data—and introduces regeneration techniques used to restore the signal's original square-edge characteristics, ensuring reliable data recovery.

### 2. Equipment Requirements
* **Emona Telecoms-Trainer 101** (plus power jack)
* **Dual Channel 20MHz Oscilloscope**
* **2x Emona Telecoms-Trainer 101 Oscilloscope Leads**
* **Assorted Emona Telecoms-Trainer 101 Patch Leads**
* **1x Set of Headphones (Stereo)**
---

### 3. Procedures

#### **Part A: The effects of bandwidth limiting on PCM decoding**
1. Pass a PCM bitstream through a **Variable Bandwidth Filter** module.
2. Observe the decoding output while gradually reducing the filter's bandwidth.
3. Note the point where signal degradation causes the decoder to produce incorrect analog output.

><img width="946" height="709" alt="Part A (1)" src="https://github.com/user-attachments/assets/21c5e3a3-d3cf-4ad0-b0d9-b2ed445b6982" />

---

#### **Part B: The effects of bandwidth limiting on a digital's signal shape**
1. Generate a high-speed digital pulse train (or square wave).
2. Observe the transition from sharp "square" edges to "rounded" edges as the signal passes through a bandwidth-limiting filter.
3. Measure the rise and fall times to quantify the severity of the distortion.

><img width="945" height="708" alt="Part B" src="https://github.com/user-attachments/assets/3d623074-2016-4f25-bc87-60610b0f7513" />

---

#### **Part C: Restoring Digital Signals**
1. Route the "rounded" (bandwidth-limited) pulse train into a **Comparator** or **Regenerator** circuit.
2. Adjust the threshold level to clean up the signal edges.
3. Compare the restored square-wave output to the original input pulse train to verify that the signal integrity has been recovered.

><img width="943" height="707" alt="Part C" src="https://github.com/user-attachments/assets/5ddb2471-8c90-427e-a457-ca86e6f90e8c" />
><img width="948" height="708" alt="Part C (2)" src="https://github.com/user-attachments/assets/f55f578f-e899-4d9c-aa6d-f93f7c4c10e0" />

---

### 4. Summary, Results, and Learnings

#### **Summary & Results**
* **Observations:**
*    * **Degradation:** Bandwidth limiting effectively rounded off the sharp transitions of digital bits, which, if left uncorrected, leads to severe bit errors.
    * **Restoration:** The regenerator/comparator successfully "sharpened" the signal by mapping the rounded inputs back to defined binary thresholds.
* **Result:** Successfully demonstrated that signal quality can be recovered even after severe transmission-induced distortion.

#### **Key Learnings**
* **ISI Awareness:** I learned that bandwidth is the fundamental enemy of high-speed digital signals; limited bandwidth spreads pulses in time, causing them to interfere with adjacent bits (ISI).
* **Signal Regeneration:** I realized that digital systems are inherently more robust than analog ones because we can "re-make" the signal at any point in the path using a simple comparator.
* **Practical Design:** I gained insight into why communication hardware must be designed with careful consideration of the trade-off between channel capacity (bandwidth) and the error rate of the received data.
</details>
---

**End of Lab Manual Compilation**
