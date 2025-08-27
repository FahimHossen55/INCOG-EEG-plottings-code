# EEG Signal Analysis and Visualization Toolkit

A comprehensive Python toolkit for EEG signal analysis, power spectral density computation, brain electrical activity mapping (BEAM), and correlation analysis across different cognitive workload conditions.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Data Format](#data-format)
- [Usage](#usage)
- [Code Structure](#code-structure)
- [Output Files](#output-files)
- [Key Measurements](#key-measurements)
- [Citation](#citation)

## 🔬 Overview

This toolkit provides advanced EEG signal processing capabilities for researchers and practitioners working with electroencephalography data. It includes multiple analysis methods for frequency domain analysis, topographic brain mapping, and correlation studies across different cognitive states.

## ✨ Features

### 1. Power Spectral Density (PSD) Analysis
- **Clean vs Noisy Comparison**: Side-by-side and overlay PSD plots
- **Cognitive Workload Analysis**: Four-condition comparison (No, Low, Moderate, High workload)
- **Frequency Band Analysis**: Automatic detection and quantification of Delta, Theta, Alpha, Beta, and Gamma bands
- **Publication-Quality Plots**: High-resolution (1300 DPI) figures with customizable formatting

### 2. Comprehensive Frequency Analysis
- **Multiple Methods**: PSD, FFT, Peak Detection, Hilbert Transform
- **Dominant Frequency Detection**: Automatic identification of peak frequencies
- **Band-Specific Power Analysis**: Quantitative power measurements for each frequency band
- **Statistical Summaries**: Alpha/Theta ratios and relative power percentages

### 3. Brain Electrical Activity Mapping (BEAM)
- **Topographic Visualization**: 2D brain maps showing spatial power distribution
- **Multi-Condition Comparison**: Theta and Alpha band comparisons across workload conditions
- **Standard 10-20 Electrode System**: Automatic channel mapping and validation

### 4. Correlation Analysis
- **Channel Correlation Matrices**: Inter-channel correlation analysis
- **Workload Comparison**: Correlation differences across cognitive states
- **Difference Mapping**: Visual representation of correlation changes

## 🛠 Requirements

```python
# Core Dependencies
mne >= 1.4.0           # EEG data processing
matplotlib >= 3.5.0    # Plotting and visualization
numpy >= 1.21.0        # Numerical computations
scipy >= 1.7.0         # Signal processing
pandas >= 1.3.0        # Data manipulation
seaborn >= 0.11.0      # Statistical visualization
```

## 📦 Installation

1. **Clone or download the repository:**
```bash
git clone <your-repository-url>
cd eeg-analysis-toolkit
```

2. **Install required packages:**
```bash
pip install mne matplotlib numpy scipy pandas seaborn
```

3. **Verify installation:**
```python
import mne
import matplotlib.pyplot as plt
import numpy as np
print("All packages installed successfully!")
```

## 📁 Data Format

### Supported File Formats
- **EDF/EDF+ files** (European Data Format)
- Standard 10-20 electrode system
- Sampling rates: 256-1000 Hz recommended

### File Naming Convention
```
subject_condition.edf
Examples:
- sub02_nw.edf  (No Workload)
- sub02_lw.edf  (Low Workload)
- sub02_mw.edf  (Moderate Workload)
- sub02_hw.edf  (High Workload)
- Clean_276.EDF (Clean signal)
- Noisy_256.EDF (Noisy signal)
```

### Data Structure Requirements
- Channels should follow standard EEG naming (e.g., "Fp1", "F3", "C3")
- Minimum duration: 10 seconds for reliable analysis
- Recommended: 1-5 minutes per condition

## 🚀 Usage

### 1. Basic PSD Analysis (Clean vs Noisy)

```python
# Update file paths
edf_clean = 'path/to/Clean_276.EDF'
edf_noisy = 'path/to/Noisy_256.EDF'

# Run the PSD comparison analysis
# Outputs: 4 high-resolution PSD comparison plots
```

**Generated Files:**
- `psd_comparison_side_by_side.png`
- `psd_overlay_comparison.png`
- `psd_clean_enhanced.png`
- `psd_noisy_enhanced.png`

### 2. Comprehensive Frequency Analysis

```python
# Analyzes single EDF file with multiple methods
edf_clean = 'path/to/your/file.EDF'

# Run the frequency analysis module
# Outputs: Multi-panel frequency analysis plot + statistics
```

**Features:**
- Time domain peak detection
- FFT magnitude spectrum
- Instantaneous frequency analysis
- Band-specific power quantification

### 3. Cognitive Workload PSD Comparison

```python
# Update paths for 4 workload conditions
edf_nw = 'path/to/sub02_nw.edf'  # No workload
edf_lw = 'path/to/sub02_lw.edf'  # Low workload
edf_mw = 'path/to/sub02_mw.edf'  # Moderate workload
edf_hw = 'path/to/sub02_hw.edf'  # High workload

# Run the cognitive workload analysis
```

**Output:**
- `EEG_Cognitive_Workload_PSD_Wide_Format.png` (1300 DPI, publication-ready)

### 4. BEAM Topographic Analysis

```python
# Configure file paths
files = {
    "No_Workload": "path/to/sub02_nw.edf",
    "Workload": "path/to/sub02_hw.edf"
}

# Run the BEAM analysis module
# Generates: 1×4 grid of topographic maps
```

### 5. Correlation Analysis

```python
# Single comparison (Clean vs Noisy)
file_clean = "path/to/sub07_nw.edf"
file_noisy = "path/to/sub07_hw.edf"

# Multi-condition comparison
edf_files = {
    "No Workload": "path/to/sub07_nw.edf",
    "Low Workload": "path/to/sub07_lw.edf",
    "Moderate Workload": "path/to/sub07_mw.edf",
    "High Workload": "path/to/sub07_hw.edf"
}
```

## 📊 Analysis Modules

### PSD Clean vs Noisy Comparison
- **Purpose**: Compare signal quality between clean and artifact-contaminated EEG
- **Methods**: Welch's method for PSD computation
- **Outputs**: 4 comparison visualizations

### Multi-Method Frequency Analysis
- **Purpose**: Comprehensive frequency domain analysis using multiple approaches
- **Methods**: PSD, FFT, peak detection, Hilbert transform
- **Outputs**: Statistical summary + 4-panel visualization

### Cognitive Workload PSD Analysis
- **Purpose**: Compare brain activity across different cognitive load conditions
- **Methods**: High-resolution PSD with publication-quality formatting
- **Outputs**: Wide-format comparison plot (12"×6")

### BEAM Topographic Mapping
- **Purpose**: Spatial visualization of brain electrical activity
- **Methods**: Channel-wise power mapping on standard 10-20 layout
- **Outputs**: Theta and Alpha band topographic maps

### Correlation Analysis
- **Purpose**: Inter-channel correlation analysis across conditions
- **Methods**: Pearson correlation with difference mapping
- **Outputs**: Correlation matrices and difference heatmaps

## 📈 Output Files

### High-Resolution Images (1300+ DPI)
- `EEG_Cognitive_Workload_PSD_Wide_Format.png`
- `EEG_Correlation_Comparison_final1.png`
- `EEG_Correlation_Workload_Comparison.png`

### Analysis Plots (300 DPI)
- `psd_comparison_side_by_side.png`
- `psd_overlay_comparison.png`
- `frequency_analysis_comprehensive.png`

### Vector Formats
- `.eps` and `.pdf` versions for publication

## 📊 Key Measurements

The toolkit automatically computes and reports:

### Frequency Domain
- **Dominant frequencies** per condition
- **Band-specific power** (Delta, Theta, Alpha, Beta, Gamma)
- **Relative power percentages**
- **Alpha/Theta ratio**
- **Power spectral density curves**

### Statistical Measures
- **Mean power ratios** between conditions
- **Frequency resolution** and analysis parameters
- **Correlation coefficients** between channels
- **Correlation differences** across conditions

### Example Output:
```
KEY MEASUREMENTS FOR YOUR PAPER
• Sampling Frequency: 256.0 Hz
• Analysis Duration: 61.0 seconds
• Dominant Alpha Frequency: 10.2 Hz
• Overall Dominant Frequency: 8.7 Hz
• Alpha/Theta Ratio: 1.45

Band-specific power analysis:
 Delta ( 1- 4 Hz): Clean=2.45e-12, Noisy=3.67e-12, Ratio=1.50
 Theta ( 4- 8 Hz): Clean=1.82e-12, Noisy=2.91e-12, Ratio=1.60
 Alpha ( 8-13 Hz): Clean=2.64e-12, Noisy=3.12e-12, Ratio=1.18
  Beta (13-30 Hz): Clean=8.93e-13, Noisy=1.24e-12, Ratio=1.39
 Gamma (30-40 Hz): Clean=5.21e-13, Noisy=7.85e-13, Ratio=1.51
```

## 🔧 Customization Options

### Plot Styling
- **Font**: Times New Roman (publication standard)
- **DPI**: Adjustable (300-1300 DPI)
- **Colors**: Customizable color schemes
- **Size**: Configurable figure dimensions

### Analysis Parameters
- **Frequency Range**: Adjustable (default: 1-40 Hz)
- **FFT Length**: Configurable (default: 2048-4096)
- **Filter Settings**: Bandpass filter parameters
- **Frequency Bands**: Customizable band definitions

### Channel Selection
- **Auto-detection**: Automatic standard 10-20 channel mapping
- **Manual Selection**: Specify channels of interest
- **Quality Control**: Automatic bad channel detection

## 📚 Citation

If you use this toolkit in your research, please cite:

```bibtex
@software{eeg_analysis_toolkit,
  title={EEG Signal Analysis and Visualization Toolkit},
  author={[Your Name]},
  year={2024},
  note={Python toolkit for EEG signal processing and cognitive workload analysis}
}
```

## 🐛 Troubleshooting

### Common Issues

1. **File not found errors**
   - Verify file paths are correct
   - Ensure EDF files are in the specified directory

2. **Channel naming issues**
   - Check if your EDF uses standard 10-20 naming
   - Modify channel renaming function if needed

3. **Memory errors with large files**
   - Reduce segment duration for analysis
   - Use lower FFT resolution (n_fft parameter)

4. **Plot display issues**
   - Ensure matplotlib backend is properly configured
   - Try `plt.switch_backend('Agg')` for headless environments

### Performance Tips
- Use `preload=True` for faster processing
- Set `verbose=False` to reduce console output
- Process shorter segments for memory efficiency

## 📞 Support

For questions, issues, or contributions:
- Create an issue in the repository
- Check the troubleshooting section
- Review MNE-Python documentation for EEG-specific questions

---
