<div align="center">

# 【 VEHISOUND_ANALYZER 】

### Engine Identification using Acoustic Signal Analysis (ML)


███████╗██╗ ██╗██╗ ██╗██╗███████╗ ██████╗ ██╗ ██╗███╗ ██╗██████╗
██╔════╝██║ ██║██║ ██║██║██╔════╝██╔═══██╗██║ ██║████╗ ██║██╔══██╗
███████╗██║ ██║███████║██║█████╗ ██║ ██║██║ ██║██╔██╗ ██║██║ ██║
╚════██║██║ ██║██╔══██║██║██╔══╝ ██║ ██║██║ ██║██║╚██╗██║██║ ██║
███████║╚██████╔╝██║ ██║██║██║ ╚██████╔╝╚██████╔╝██║ ╚████║██████╔╝
╚══════╝ ╚═════╝ ╚═╝ ╚═╝╚═╝╚═╝ ╚═════╝ ╚═════╝ ╚═╝ ╚═══╝╚═════╝


</div>

---

## 🔍 Classification Result

```bash
> VEHICLE_TYPE        : CAR
> SIGNAL_MATCH        : 51.1%
⚡ Extracted Signal Features
Spectral Centroid   : 3278.2 Hz
Total Energy        : 1.41E+7 J
Dominant Frequency  : 0.05 kHz
Band Energy Ratio   : 4.518
📊 Signal Visualization
Time Domain (Waveform)
| █▂▃▅▆▇▆▅▃▂▁▂▃▅▇▆▅▃▂ |
Frequency Domain (FFT)
| ▂▃▇█▆▅▃▂▁▁▂▃▂▁ |
⚙️ System Pipeline
Audio Input (.wav)
      ↓
Signal Processing (FFT)
      ↓
Feature Extraction (21 features)
      ↓
SVM Classifier
      ↓
Prediction Output
🧠 Model Info
Model          = Support Vector Machine (SVM)
Kernel         = RBF
C              = 10
Accuracy       = 98.4%
Cross-Validation = 97.9% ± 0.4%
🚀 Commands
[ ANALYZE_NEW_FILE ]
[ DOWNLOAD_REPORT ]
🧨 Insight

This system transforms raw sound into structured intelligence —
enabling machines to recognise vehicles purely through acoustic signatures.

<div align="center">

⚡ Built by Thavasi