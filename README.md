# Signal Processing MATLAB

> ## **Author : Bhaswati Biswas**


## Repository Contents

1. **`Signal_Processing.ipynb`** : Comprehensive time-domain and time-frequency signal analysis covering:
   * **Waveform Synthesis & Noise Modeling** : Clean and noisy sinusoidal/square wave generation and statistical noise inspection.
   * **Time-Frequency Spectrogram Analysis** : Short-Time Fourier Transform (`specgram`) visualization of noisy square waves and seismic signals.
   * **Digital Bandpass Filtering & ROI Extraction** : Zero-phase Butterworth bandpass filtering (`0.5 Hz – 5 Hz` using `butter` and `filtfilt`) on WANC seismic waveform data and Region of Interest (`10s – 30s`) isolation.
   * **Continuous Wavelet Transform (CWT) Scalogram** : Multi-resolution time-frequency scalogram representation of filtered seismic signals.
   * **Interactive Seismic Signal Explorer** : Interactive waveform visualization with quake arrival detection (`20.56 s`) and panning range slider.

> ## Tools & Libraries

1. **GNU Octave / MATLAB** (`octave-signal` package for digital filtering, STFT spectrogram, and CWT scalogram)
2. **Python & Oct2Py** (Jupyter / Google Colab environment integration)
3. **NumPy & SciPy** (Numerical array processing and signal handling)
4. **Plotly & Matplotlib** (Interactive time-series exploration and static visualization)
5.
Signal processing and time-frequency analysis implementations - covering waveform synthesis, spectrogram and scalogram visualization, cross-correlation signal alignment, bandpass filtering, and spectral peak detection.
