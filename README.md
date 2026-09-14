# Prism-SQA: An Interpretable and Adaptable Neural Framework for sEMG Signal Quality Assessment

Surface electromyography (sEMG) is highly susceptible to contamination from various noise sources, including power-line interference, baseline drift, ECG leakage, spike artifacts, and high-frequency noise.  
Reliable signal quality assessment (SQA) is critical for preventing poor-quality recordings from propagating downstream into clinical analysis, diagnosis, or human–machine interfaces.

Recent neural network (NN)-based SQA models achieve strong performance, but their **black-box nature limits clinical trust** and their **tight coupling between model training and metric design restricts adaptability** to different applications.

**Prism-SQA** addresses these limitations by introducing an interpretable and customizable SQA pipeline grounded in physiology-aware source separation.

---

## ✨ Key Features

### 🔍 **1. Interpretable SQA via Physiology-Aware Source Separation**
Prism-SQA decomposes each input into:
- **Clean sEMG component**
- **Five contaminant-specific components**  
  `PLI`, `LFN`, `ECG`, `SPK`, `HFN`

The network architecture is based on a U-Net + BiLSTM hybrid, enforcing both local waveform sensitivity and long-range temporal modeling.

### 🧪 **2. Contaminant Fingerprint Verifier (CFV)**
Each separated component is validated using physiologically grounded cues:
- Temporal structure
- Spectral signatures (e.g., 50/60 Hz harmonics for PLI)
- Energy distribution patterns

CFV removes spurious or physiologically implausible artifacts before quality estimation.

### ⚙️ **3. Adaptable Quality Index Computation**
Quality indices are computed **after component verification**, enabling:
- Redefinition of quality metrics without retraining
- Application-specific customization
- Consistent and transparent quality evidence

---

## 📁 Repository Structure

