This plugin removes low-frequency drifts, flatline channels, noisy channels, short-time bursts and incompletely repaired segments from the data. Hopefully parameter tuning should be the exception when using this function -- however, there are 3 parameters governing how aggressively bad channels, bursts, and irrecoverable time windows are being removed, plus several detail parameters that only need tuning under special circumstances.

Notes: This plugin uses the Signal Processing toolbox for pre- and post-processing of the data (removing drifts, channels and time windows); the core ASR method (clean_asr) does not require this toolbox but you will need high-pass filtered data if you use it directly.

Below we detail the GUI interface. Individual function contain additional help information.

![](gui_interface.png)

(1) Activate this option if the data has not been high pass filtered yet. If you use this option, the edit box in (2) allow setting the transition band for the high-pass filter in Hz. This is formatted as[transition-start, transition-end]. Default is 0.25 to 0.75 Hz.

3. 


The third box means that if a channel is correlated to the surrounding channels less than 0.8, the channels is rejected. If it rejects too many channels, use less value.
The fourth box is disabled (-1) because line noise is supposed to be already taken care of.
The fifth box is the ASR. This is what it does.
Find calibration data (i.e. the cleanest part of data)
Apply 0.5-s sliding window principal component analysis (PCA) on the continuous data.
Classify PCs into high variance (in this case, 8 standard deviation from the calibration data) or normal variance.
Reconstruct high variance subspace (i.e. group of channels associated by a PC) with normal variance subspace. An important assumption is that neighboring channels are heavily correlated due to volume conductance and scalp mixing (by the way... because of this, the central limit theorem works and the scalp channel signals become closer to Gaussian than source signals; this guarantees ICA. See also Arnaud Delorme's explanation of ICA as non-Gaussianity maximization). This is how one can estimate a signal of one channel from signals of adjacent channels. From my experience, I would advice that one should start with very lax value, such as 10-20, to use it sparingly to correct only absolutely bad glitches that critically influences ICA's performance. Nima's result showed that ASR with SD=20 produced the best result. My interpretation for this is that we should let ICA explain the data as much as possible so the correction using PCA-based method should be minimized, and the empirical balancing point is somewhere around 10-20.
The sixth box is the window rejection criterion. If more than 0.25 of channels are judged to be bad even after ASR, the window will be rejected.