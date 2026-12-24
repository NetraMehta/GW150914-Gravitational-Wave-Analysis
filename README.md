# Gravitational-Wave Signal Analysis of GW150914

### Measuring the Chirp Mass of GW150914 Using Public LIGO Data

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NetraMehta/GW150914-Gravitational-Wave-Analysis/blob/main/GW150914_Analysis.ipynb)

## Overview

This project investigates the gravitational-wave signal from **GW150914**, the first directly detected gravitational-wave event, resulting from the merger of two black holes on 14 September 2015.

Using publicly available strain data from the LIGO Hanford (H1) and Livingston (L1) detectors, the project focuses on extracting the gravitational-wave signal from detector noise and estimating the physical parameters of the binary black-hole system.

The analysis progresses from basic signal processing techniques to relativistic waveform modelling and matched filtering, with particular emphasis on estimating the **chirp mass**.

## Objectives

- Analyse raw gravitational-wave strain data from both LIGO detectors.
- Characterise detector noise using Amplitude Spectral Density (ASD).
- Extract the gravitational-wave signal using whitening and bandpass filtering.
- Identify the characteristic chirp through spectrograms and Q-transforms.
- Estimate the chirp mass using Newtonian and post-Newtonian inspiral models.
- Perform full inspiral-merger-ringdown waveform matching using IMRPhenomD.
- Investigate statistical and systematic uncertainties.
- Compare the measured parameters with published GW150914 results.

## Methodology

The project follows a systematic signal-analysis workflow:

1. **Data Acquisition:** Retrieve 4096 Hz strain data for H1 and L1 from the Gravitational Wave Open Science Center (GWOSC), including separate off-source data for noise estimation.

2. **Raw Strain Analysis:** Examine the 32-second detector data and investigate why the gravitational-wave signal is not directly distinguishable in the unprocessed strain.

3. **Noise Characterisation:** Estimate the detector noise spectrum using Welch's method and compare the sensitivity of both detectors.

4. **Signal Extraction:** Apply whitening and a 35–450 Hz bandpass filter to suppress noise and reveal the gravitational-wave signal.

5. **Time-Frequency Analysis:** Generate standard spectrograms and Q-transforms to identify the increasing frequency and amplitude characteristic of the chirp.

6. **Inspiral Parameter Estimation:** Fit the observed frequency evolution using Newtonian and 3.5PN inspiral models to estimate the chirp mass.

7. **Full Waveform Analysis:** Use matched filtering with the IMRPhenomD waveform model, incorporating the inspiral, merger and ringdown phases.

8. **Uncertainty Analysis and Validation:** Investigate the effects of detector noise, calibration and analysis choices, and compare the results with published measurements.

## Key Results

The main parameter estimates obtained from the analysis are summarised below.

| Parameter | Estimated value |
|---|---:|
| Chirp mass (full waveform, spin free) | 30.5 ± 1.3 M☉ |
| Chirp mass (full waveform, zero spin) | 31.3 ± 0.5 M☉ |
| Chirp mass (3.5PN inspiral) | 28.7 ± 3.1 M☉ |
| Chirp mass (Newtonian inspiral) | 37.5 ± 3.7 M☉ |
| Signal duration (35 Hz to merger) | 0.13 ± 0.04 s |
| Peak frequency | 164 ± 26 Hz |

The primary full-waveform estimate of 30.5 ± 1.3 M☉ is consistent with the published detector-frame chirp mass of approximately 30.7 ± 1.2 M☉.

An important result is the difference between the Newtonian and relativistic estimates. The Newtonian approximation overestimates the chirp mass because relativistic effects become significant as the black holes approach merger.

## Tools and Technologies

- **Programming:** Python
- **Numerical Computing:** NumPy, SciPy, Pandas
- **Visualisation:** Matplotlib
- **Gravitational-Wave Analysis:** GWpy, GWOSC
- **Waveform Modelling:** LALSuite (IMRPhenomD)
- **Development Environment:** Google Colab, Jupyter Notebook

## Repository Contents

| File | Description |
|---|---|
| `GW150914_Analysis.ipynb` | Complete analysis notebook containing implementation, visualisations and results |
| `GW150914_Report.docx` | Detailed project report documenting the methodology, results and conclusions |
| `GW_Signal_Analysis_Project_Guide.md` | Project guide and analysis roadmap |
| `requirements.txt` | Python dependencies required for the analysis |

## Running the Project

The analysis was developed and executed using Google Colab.

**Option 1: Google Colab (Recommended)**

Click the Open in Colab badge at the top of this README to open the notebook directly.

Execute the notebook cells sequentially. The required strain data are retrieved directly from GWOSC.

**Option 2: Local Environment**

Clone the repository:

```bash
git clone https://github.com/NetraMehta/GW150914-Gravitational-Wave-Analysis.git
cd GW150914-Gravitational-Wave-Analysis
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `GW150914_Analysis.ipynb` and execute the cells sequentially.

Note: LALSuite installation may require additional system dependencies depending on the local operating system.

## References

1. Abbott et al. (2016). *Observation of Gravitational Waves from a Binary Black Hole Merger.* Physical Review Letters. [arXiv:1602.03837](https://arxiv.org/abs/1602.03837)

2. Abbott et al. (2021). *Open data from the first and second observing runs of Advanced LIGO and Advanced Virgo.* SoftwareX. [DOI: 10.1016/j.softx.2021.100658](https://doi.org/10.1016/j.softx.2021.100658)

3. Abbott et al. (2016). *The Basic Physics of the Binary Black Hole Merger GW150914.* [arXiv:1608.01940](https://arxiv.org/abs/1608.01940)

4. Khan et al. (2016). *Frequency-domain gravitational waves from non-precessing black-hole binaries II: Parameter estimation.* [arXiv:1508.07253](https://arxiv.org/abs/1508.07253)

5. Abbott et al. (2016). *Properties of the Binary Black Hole Merger GW150914.* [arXiv:1602.03840](https://arxiv.org/abs/1602.03840)

6. Abbott et al. (2020). *A Guide to LIGO–Virgo Detector Noise and Extraction of Transient Gravitational-Wave Signals.* [arXiv:1908.11170](https://arxiv.org/abs/1908.11170)

## Acknowledgements

This research has made use of data and software obtained from the Gravitational Wave Open Science Center (GWOSC), a service of the LIGO Laboratory, the LIGO Scientific Collaboration, the Virgo Collaboration and KAGRA.

