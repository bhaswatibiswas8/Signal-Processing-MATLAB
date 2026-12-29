# Signal Processing MATLAB

> ## **Author : Bhaswati Biswas**
>
> 
Signal processing and time-frequency analysis implementations - covering waveform synthesis, spectrogram and scalogram visualization, cross-correlation signal alignment, bandpass filtering, and spectral peak detection.


### Repository Contents

1. **`Signal_Processing.ipynb`** : Comprehensive time-domain and time-frequency signal analysis covering:
   * **Waveform Synthesis & Noise Modeling** : Clean and noisy sinusoidal/square wave generation and statistical noise inspection.
   * **Time-Frequency Spectrogram Analysis** : Short-Time Fourier Transform (`specgram`) visualization of noisy square waves and seismic signals.
   * **Digital Bandpass Filtering & ROI Extraction** : Zero-phase Butterworth bandpass filtering (`0.5 Hz – 5 Hz` using `butter` and `filtfilt`) on WANC seismic waveform data and Region of Interest (`10s – 30s`) isolation.
   * **Continuous Wavelet Transform (CWT) Scalogram** : Multi-resolution time-frequency scalogram representation of filtered seismic signals.
   * **Interactive Seismic Signal Explorer** : Interactive waveform visualization with quake arrival detection (`20.90 s`) on filtered sesmic waveforms.
   * 

> ## Tools & Libraries

1. **MATLAB**
2. **Python** 
3. **NumPy & SciPy**
