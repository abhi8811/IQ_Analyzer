# IQ Analyzer

A single-file, browser-based viewer for IQ captures. Open `index.html` in any modern browser — no install needed. Files are read locally in the browser; nothing is uploaded.

## Supported formats
Hex text (0x#### int16), CF32, CF64, CS16, CS8, CU8, 32-bit packed word `.bin` (Q low / I high),
MATLAB `.mat` (variable `Y`, `XDelta` for sample rate), CSV (I,Q per line or alternating lines),
space-separated text, and Signal Hound `.iq` + `.xml`.

## Plots
Magnitude, I/Q, spectrum (PSD with RBW/window/gain), instantaneous phase,
IQ constellation (raw or OFDM subcarrier demod), and single-symbol OFDM FFT.

Also: 6 superimposable traces with Hold, 4 markers with delta readout, I/Q swap,
arithmetic shift right, resampling, and CSV export of raw integer samples.

Needs internet once to load Plotly and pako from their CDNs.
