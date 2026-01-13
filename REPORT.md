# Note Detection Algorithm Analysis

This report analyzes the note detection algorithm used in the Tuner codebase (`de.moekadu.tuner`). The goal is to provide a deep understanding of the signal processing pipeline, algorithms, and mathematical optimizations to facilitate reuse for speech acoustics.

## 1. High-Level Pipeline Overview

The application follows a standard digital signal processing (DSP) pipeline:

1.  **Data Acquisition**: Captures raw audio (PCM 16-bit Mono, 44.1kHz).
2.  **Buffering**: Data is collected into overlapping windows (default 4096 samples, ~93ms).
3.  **Preprocessing**: Windowing (Hamming/Hann) is applied to reduce spectral leakage.
4.  **Frequency Detection (Hybrid Approach)**:
    *   **Time Domain**: Autocorrelation is used to estimate the fundamental frequency (pitch) and handle octave errors.
    *   **Frequency Domain**: FFT is used to compute the spectrum and precisely refine the frequency estimate using phase information.
5.  **Post-Processing**: Results are filtered for noise, smoothed over time, and mapped to musical notes.

## 2. Detailed Algorithm Breakdown

### 2.1. Spectral Analysis (FFT)
*   **Implementation**: `RealFFT.kt` implements a custom Split-Radix (or similar optimized) Fast Fourier Transform.
*   **Why Custom?**: It is optimized for **real-valued inputs**. Standard FFTs work on complex numbers. Since audio is real, the code packs two real sequences into one complex sequence, computes the FFT, and then unpacks it. This reduces computation by nearly 50%.
*   **Output**: Produces a `FrequencySpectrum` containing:
    *   Complex coefficients (Real + Imaginary).
    *   Power Spectrum ($Amplitude^2$).

### 2.2. Autocorrelation (Time Domain)
*   **Purpose**: Autocorrelation is robust for finding the "periodicity" of a signal, which corresponds to the fundamental frequency (pitch). It is often more reliable than simple spectral peak picking for pitch detection.
*   **Optimization (The "Wiener-Khinchin" Shortcut)**:
    *   Instead of computing autocorrelation directly ($O(N^2)$), the code uses the FFT:
        $$ \text{Autocorrelation}(x) = \text{IFFT}(|\text{FFT}(x)|^2) $$
    *   This reduces complexity to $O(N \log N)$.
    *   **File**: `Correlation.kt`

### 2.3. Hybrid Frequency Detection
The system uses both domains to ensure accuracy and stability:

1.  **Initial Estimate (Autocorrelation)**: `CorrelationBasedFrequency.kt` finds the global maximum in the autocorrelation array.
    *   **Subharmonic Check**: It explicitly checks for "octave errors" (detecting a note an octave too low). If a peak exists at $T/2$ or $T/3$ that is strong enough, it prefers the higher frequency.
2.  **Refinement (Harmonic Matching)**: `Harmonics.findBestMatchingHarmonics` uses the initial estimate to look for a series of harmonic peaks in the frequency spectrum.
3.  **Inharmonicity Handling**: Real strings are "stiff," causing harmonics to be slightly sharp ($f_n > n \cdot f_1$). `HarmonicPredictor.kt` models this using a polynomial:
    $$ f_n \approx n \cdot f_1 \cdot (1 + \beta n) $$
    This allows the algorithm to track harmonics even when they deviate from the ideal integer multiples.

## 3. Optimizations & "Mathematical Shortcuts"

The codebase employs several sophisticated optimizations for performance and precision:

1.  **Parabolic Interpolation (`MaximumOfPolynomialFit.kt`)**:
    *   **Problem**: FFT and Autocorrelation are discrete. The true peak usually lies *between* two samples.
    *   **Solution**: The code fits a parabola (Lagrange polynomial) through the peak sample and its two neighbors. The maximum of this parabola gives the **sub-sample location**, providing much higher frequency resolution than the bin width allows.

2.  **Phase Vocoder Technique (`AccurateSpectrumPeakFrequency.kt`)**:
    *   **Problem**: Even with interpolation, spectral resolution is limited by window size.
    *   **Solution**: The code compares the **phase difference** between two overlapping FFT frames.
    *   $$ \Delta \phi = \phi_2 - \phi_1 $$
    *   The rate of phase change is directly proportional to the precise frequency deviation from the bin center. This is a standard technique in high-quality pitch shifters and vocoders.

3.  **Real-FFT Optimization**:
    *   As mentioned, leveraging the symmetry of real-valued signals to halve the FFT computation time.

4.  **Precomputed Tables**:
    *   Sine/Cosine tables and bit-reversal tables are pre-calculated in `RealFFT` to avoid expensive runtime trigonometry.

## 4. Reusability for Speech Acoustics

The existing algorithm is **highly suitable** for speech pitch tracking (fundamental frequency $F_0$ detection).

### What to Reuse:
*   **Autocorrelation (or YIN-like logic)**: Speech is quasi-periodic. The autocorrelation method used here is the gold standard for finding $F_0$ in speech.
*   **Subharmonic Checks**: "Creaky voice" or "vocal fry" often causes octave errors (period doubling). The subharmonic check in `findCorrelationBasedFrequency` is crucial here.
*   **Acoustic Weighting**: `AcousticWeighting.kt` supports A-weighting, which mimics human hearing sensitivity. This is excellent for speech analysis to focus on the audible band.

### Specific Considerations for Speech:
1.  **Formants vs. Pitch**: In instruments, harmonics are the main spectral feature. In speech, **formants** (resonances of the vocal tract) modify the spectral envelope.
    *   *Advice*: The `Harmonics` class tracks individual harmonic peaks. For speech, you might be more interested in the **spectral envelope** (formants F1, F2, F3). You might need to add Linear Predictive Coding (LPC) or Cepstral analysis (Cepstrum) if you need to extract formants.
2.  **Unvoiced Sounds**: Speech contains unvoiced sounds (s, f, t) which are noise-like.
    *   *Advice*: The `FrequencyEvaluator` has a `maxNoise` parameter (derived from autocorrelation peak height). Use this to classify Voiced vs. Unvoiced segments. Low correlation = Unvoiced.
3.  **Pitch Range**:
    *   Instruments: Very wide range (27Hz - 4000Hz+).
    *   Speech: Narrower (80Hz - 300Hz typical for fundamental).
    *   *Action*: Adjust `frequencyMin` and `frequencyMax` in `FrequencyDetectionResultCollector` to avoid false positives outside the human vocal range.

## 5. Summary of Key Files

| Component | File | Key Logic |
| :--- | :--- | :--- |
| **Input** | `SoundSource.kt` | Ring buffer management, overlaps. |
| **FFT** | `RealFFT.kt` | Optimized Real-input FFT. |
| **AutoCorr** | `Correlation.kt` | FFT-based Autocorrelation ($O(N \log N)$). |
| **Pitch** | `CorrelationBasedFrequency.kt` | Peak picking + Subharmonic logic. |
| **Precision** | `MaximumOfPolynomialFit.kt` | Parabolic interpolation. |
| **Precision** | `AccurateSpectrumPeakFrequency.kt` | Phase difference method. |
| **Smoothing** | `OutlierRemovingSmoother.kt` | Moving average + outlier rejection. |
