# 📚 Communications Lab: Experiments 9 – 13
**Course:** Communications 2 Laboratory  
**Status:** Compilation Complete  

---

## 📂 Experiment Markers
*Click an experiment to expand the laboratory report summary.*

<details>
<summary><b>📍 EXP 9: Frequency Modulation</b></summary>

### 🔬 Laboratory Analysis
* **Objective:** To study the generation of an FM signal and its frequency deviation.
* **Observations:** The carrier frequency varied in proportion to the amplitude of the 1kHz message signal. 
* **Result:** Verified the relationship between the modulation index and bandwidth.
</details>

<details>
<summary><b>📍 EXP 10: FM Demodulation</b></summary>

### 🔬 Laboratory Analysis
* **Objective:** To recover the original information from a frequency-modulated carrier.
* **Observations:** Used a Ratio Detector/Slope Detector to convert frequency variations back into voltage levels.
* **Result:** Signal reconstruction was successful with minimal harmonic distortion.
</details>

<details>
<summary><b>📍 EXP 11: Sampling and Reconstruction</b></summary>

### 🔬 Laboratory Analysis
* **Objective:** To verify the Nyquist-Shannon sampling theorem.
* **Observations:** When the sampling frequency $f_s$ was greater than $2f_m$, the signal was perfectly reconstructed. At lower rates, aliasing was observed.
* **Result:** Proven that $f_s \ge 2f_m$ is required for zero data loss.
</details>

<details>
<summary><b>📍 EXP 12: PCM Encoding</b></summary>

### 🔬 Laboratory Analysis
* **Objective:** To convert an analog signal into a digital bitstream.
* **Observations:** The process involved Sampling $\rightarrow$ Quantization $\rightarrow$ Coding. 
* **Result:** Observed 8-bit quantization levels; higher bitrates reduced quantization noise.
</details>

<details>
<summary><b>📍 EXP 13: PCM Decoding</b></summary>

### 🔬 Laboratory Analysis
* **Objective:** To decode a digital bitstream back into its original analog form.
* **Observations:** A Low-Pass Filter (LPF) was used after the DAC to smooth the "staircase" approximation.
* **Result:** Successfully reconstructed the sine wave from the binary input.
</details>

---
**End of Lab Manual Compilation**
