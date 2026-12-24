# Gravitational-Wave Signal Analysis: Project Guide

Analyse public LIGO strain data for the binary black-hole merger **GW150914**, extract the signal from detector noise, and estimate its basic physical parameters.

**Data source:** [Gravitational Wave Open Science Center (GWOSC)](https://gwosc.org/)

---

## Contents

1. [Overview](#1-overview)
2. [Roadmap](#2-roadmap)
3. [Deliverables Checklist](#3-deliverables-checklist)
4. [Key Terms](#4-key-terms)
5. [Reading](#5-reading)
6. [Signal Processing](#6-signal-processing)
7. [Python and Tools](#7-python-and-tools)
8. [Data Links](#8-data-links)
9. [Report Structure](#9-report-structure)
10. [Getting Help](#10-getting-help)

---

## 1. Overview

When two black holes orbit each other and merge, they emit gravitational waves. When these waves pass through the LIGO detectors, they stretch and squeeze the detector arms by about one part in 10²¹. This change, recorded over time, is called the **strain**, *h(t)*.

The raw strain is dominated by noise, so the signal cannot be seen directly. After the noise is suppressed, the signal appears as a **chirp**: a short burst whose frequency and amplitude rise until the black holes merge. How quickly the frequency rises depends on the masses, which lets you estimate the **chirp mass** from the data.

**Event to analyse:** GW150914, the first gravitational wave ever detected (14 September 2015). It is loud, clean and very well documented, which makes it the best event to start with.

---

## 2. Roadmap

Each stage lists what to analyse and roughly what you should see. The expected outputs are approximate and are meant for sanity-checking your own results. They do not replace your own measurements.

### Stage 1: Set up and get the data

**What to do**
- Set up a Python notebook (Google Colab is the simplest option) with NumPy, SciPy, Matplotlib, `gwosc` and GWpy.
- Download GW150914 strain data for both LIGO detectors, **H1 (Hanford)** and **L1 (Livingston)**.
- Use the **4096 Hz** sampling rate and the **32-second** files centred on the event.
- Record the event GPS time from the GWOSC event page: **1126259462.4**.

**Expected output**
- Two arrays of 131,072 samples each (32 s × 4096 Hz).
- The data start at GPS 1126259447, so the event lies about 15–16 s into the file.

### Stage 2: Plot the raw strain

**What to analyse**
- Plot the full 32 s of strain for H1 and L1.
- Plot a zoomed window of about ±1 s around the event time.

**Expected output**
- Strain values of order 10⁻¹⁹ to 10⁻¹⁸, dominated by slow, large-amplitude low-frequency noise.
- **No visible signal.** The real signal has a peak strain of about 10⁻²¹, roughly 100–1000 times smaller than the noise.
- *Deliverable 1: raw strain plot.*

### Stage 3: Measure the detector noise

**What to analyse**
- Estimate the amplitude spectral density (ASD) of each detector, using data away from the event.
- Plot it on log-log axes over roughly 10 Hz to 2000 Hz.

**Expected output**
- A curve that is very high below about 20 Hz (seismic noise), reaches its lowest point of about 10⁻²³ /√Hz somewhere around 100–300 Hz, and rises again at higher frequencies.
- Sharp spikes, or **spectral lines**: for example, at 60 Hz and its harmonics (the US power grid) and a cluster near 500 Hz (mirror-suspension resonances).
- The H1 and L1 curves are similar but not identical.

### Stage 4: Whiten and bandpass the data

**What to analyse**
- Whiten each detector's data using its noise spectrum.
- Bandpass the result to the frequency range where the detectors are most sensitive and the signal is expected to be. Use your ASD plot to justify your band.
- Plot about 0.2–0.5 s around the event, with H1 and L1 on the same axes.

**Expected output**
- A clearly visible oscillation lasting about **0.2 s**, roughly 8 cycles, growing in frequency and amplitude, then stopping abruptly.
- The signal stands several standard deviations above the surrounding whitened noise.
- **L1 sees the signal about 7 ms before H1.**
- The two signals are **inverted** relative to each other. Shifting H1 by about 7 ms and flipping its sign lines it up with L1.
- *Deliverable 2: whitened/filtered strain.*

### Stage 5: Make the spectrogram

**What to analyse**
- Produce a time-frequency plot of about ±0.5 s around the event for each detector.
- Try both a standard spectrogram and a **Q-transform**, and compare them.

**Expected output**
- A bright, upward-curving track that rises from about **35 Hz** to over **200 Hz** in roughly 0.2 s and ends at the merger.
- The track is clearer in the Q-transform than in a standard spectrogram.
- Mark the start, peak and end of the track on the plot.
- *Deliverables 3 and 4: spectrogram and identified chirp.*

### Stage 6: Estimate parameters

**What to analyse**
- **Signal duration:** the time from when the signal enters the detectors' sensitive band to the merger.
- **Peak frequency:** the frequency at or near the merger.
- **Chirp mass:** measure how the frequency changes with time, then apply the relation between chirp mass and frequency evolution. This relation is given in *The basic physics of GW150914*; see [Reading](#5-reading).
- **Uncertainty:** repeat each measurement with reasonable variations in your choices (filter band, spectrogram resolution, where you define "start") and report the spread.

The chirp mass is defined from the two component masses as:

$$
\mathcal{M}_c = \frac{(m_1 m_2)^{3/5}}{(m_1 + m_2)^{1/5}}
$$

**Expected output (approximate)**

| Quantity | Rough expected value |
|---|---|
| Signal duration (above ~35 Hz) | ~0.2 s |
| Frequency range of the chirp | ~35 Hz to ~150–250 Hz |
| Chirp mass (detector frame) | ~30 M☉ |

A result in the range of roughly 25–35 M☉ is a good outcome for a simple analysis. A value far outside this range points to an error in units, timing or frequency measurement.

- *Deliverable 5: parameter estimates.*

### Stage 7: Compare with published values

**What to analyse**
- Retrieve the official parameters for GW150914 from the [GWOSC Event Portal](https://gwosc.org/eventapi/html/allevents/).
- Compare your estimates in a table.
- Make sure you compare like with like. Catalogs list **source-frame** masses, which are lower than the **detector-frame** masses you measure because of cosmological redshift.

**Expected output**
- Published source-frame chirp mass: about 28–29 M☉, with component masses of roughly 35 and 30 M☉. The redshift is about 0.09, so the detector-frame chirp mass is about 30–31 M☉.
- A written discussion of the differences, covering:
  - detector noise
  - filter choices
  - spectrogram resolution
  - the simple approximation breaking down near merger
  - calibration uncertainty

### Stage 8: Write up

**What to do**
- Re-run the notebook from top to bottom in a fresh session to confirm it is reproducible.
- Write the report following [Section 9](#9-report-structure).
- Include the GWOSC acknowledgement statement given on the GWOSC website.

### Optional extension

Repeat the analysis for **GW170814**, a black-hole merger also seen by Virgo, or for **GW250114**, the loudest event recorded to date, and check whether your method still gives sensible results.

> **Note:** Complete worked solutions for GW150914 exist online. Use them to check your results only after attempting each stage yourself. Every processing choice should be explained in your report.

---

## 3. Deliverables Checklist

- [ ] Raw strain plot for H1 and L1
- [ ] Noise spectrum (ASD) plot for H1 and L1
- [ ] Whitened and bandpassed strain, with H1 and L1 overlaid
- [ ] Spectrogram or Q-transform for each detector
- [ ] Chirp identified and annotated on the spectrogram
- [ ] Estimates of signal duration, peak frequency and chirp mass, each with an uncertainty
- [ ] Comparison table of your values against published values
- [ ] Discussion of noise and systematic effects
- [ ] Reproducible notebook

**Every figure should have:**
- a title
- labelled axes with units
- a legend where there is more than one line
- time shown relative to the event
- a caption stating the processing applied

---

## 4. Key Terms

| Term | Meaning |
|---|---|
| **Strain, *h(t)*** | Fractional change in detector arm length. Dimensionless, ~10⁻²¹ for real signals. |
| **H1 / L1** | LIGO Hanford and LIGO Livingston detectors. |
| **GPS time** | Seconds since 6 January 1980; the standard time label for gravitational-wave data. |
| **Fourier transform** | Expresses a signal as a combination of frequencies. |
| **PSD / ASD** | Power (or amplitude) spectral density: how much noise there is at each frequency. |
| **Whitening** | Rescaling data so that noise is equal at all frequencies, making signals stand out. |
| **Bandpass filter** | Keeps only a chosen frequency range. |
| **Spectrogram / Q-transform** | Plots showing signal strength against both time and frequency. |
| **Chirp** | A signal whose frequency and amplitude rise over time. |
| **Chirp mass** | The combination of the two masses that controls how fast the frequency rises. |
| **Solar mass (M☉)** | Mass of the Sun, ~2 × 10³⁰ kg. |
| **Detector / source frame** | Measured masses are inflated by redshift (detector frame). Catalogs also give the true values (source frame). |
| **Glitch** | A short burst of instrumental noise. |

---

## 5. Reading

**Introductions**

| Resource | Why read it |
|---|---|
| [LIGO: What are Gravitational Waves?](https://www.ligo.caltech.edu/page/what-are-gw) | Plain-language introduction to gravitational waves and how the detectors work. |
| [LIGO Science Summaries](https://www.ligo.org/science-summaries/) | Short, non-technical summaries of LIGO papers. Read the GW150914 summary first. |

**Key papers**

| Paper | Why read it |
|---|---|
| [Observation of Gravitational Waves from a Binary Black Hole Merger](https://arxiv.org/abs/1602.03837) | The GW150914 discovery paper. Figure 1 shows the kinds of plots you will produce. |
| [The basic physics of the binary black hole merger GW150914](https://arxiv.org/abs/1608.01940) | Shows how the chirp mass follows from the frequency evolution. The most important paper for Stage 6. |
| [A guide to LIGO–Virgo detector noise and extraction of transient gravitational-wave signals](https://arxiv.org/abs/1908.11170) | Explains detector noise, whitening and common pitfalls. Important for Stages 3, 4 and 7. |
| [Properties of the Binary Black Hole Merger GW150914](https://arxiv.org/abs/1602.03840) | How the official parameters were measured. Useful for Stage 7. |

---

## 6. Signal Processing

| Resource | Why use it |
|---|---|
| [3Blue1Brown: But what is the Fourier Transform?](https://www.youtube.com/watch?v=spUNpyF58BY) | The clearest visual introduction to the Fourier transform. |
| [Think DSP (Allen B. Downey), free book](https://greenteapress.com/wp/think-dsp/) | Signal processing taught through Python. The chapters on spectra, noise, filtering and spectrograms match this project closely. |
| [SciPy Signal Processing Tutorial](https://docs.scipy.org/doc/scipy/tutorial/signal.html) | Reference for filters, windows, PSD estimation and spectrograms. |

**Concepts to understand before Stage 3:**
- sampling rate and the Nyquist frequency
- the FFT
- windowing
- PSD estimation (Welch's method)
- whitening
- bandpass filtering
- spectrograms

---

## 7. Python and Tools

**Getting started**

| Resource | Why use it |
|---|---|
| [Google Colab](https://colab.research.google.com/) | Run Python notebooks in the browser with no installation. |
| [Software Carpentry: Programming with Python](https://swcarpentry.github.io/python-novice-inflammation/) | A beginner course that teaches Python, NumPy and Matplotlib using real data. |

**Libraries**

| Library | Used for |
|---|---|
| [NumPy](https://numpy.org/doc/stable/user/absolute_beginners.html) | Arrays and FFTs |
| [Matplotlib](https://matplotlib.org/stable/tutorials/index.html) | All plots |
| [SciPy (`scipy.signal`)](https://docs.scipy.org/doc/scipy/tutorial/signal.html) | Filtering, windowing, PSD estimation and spectrograms |
| [`gwosc`](https://gwosc.readthedocs.io/) | Finding event times and data files |
| [GWpy](https://gwpy.github.io/docs/stable/) | Loading GW data, ASDs, whitening, filtering and Q-transforms |

**Training**

| Resource | Why use it |
|---|---|
| [GW Open Data Workshop (free course)](https://learn.gwosc.org/collections) | The official course in gravitational-wave data analysis, with lectures, notebooks and quizzes. Take the 2026 edition. **The most useful single resource for this project.** |
| [Workshop notebooks on GitHub](https://github.com/gw-odw/odw) | The hands-on tutorial notebooks from the workshop. |
| [Workshop 2026 lectures (YouTube)](https://www.youtube.com/playlist?list=PLTzEMcfPsv9KIkPH4MQfgB328IJkoIjmc) | Recorded lectures from the 2026 workshop. |

---

## 8. Data Links

| Link | What it contains |
|---|---|
| [GW150914 data page](https://gwosc.org/events/GW150914/) | H1 and L1 strain files (HDF5, GWF, text) at 4096 Hz and 16384 Hz, in 32 s and 4096 s lengths. |
| [GWOSC Event Portal](https://gwosc.org/eventapi/html/allevents/) | All detected events, with GPS times and published parameters. Use it for the Stage 7 comparison. |
| [Download tutorial](https://gwosc.org/tutorial_get_data/) | How to find and download strain files. |
| [GWOSC API documentation](https://gwosc.org/api/v1/docs/) | Programmatic access to events and files. |
| [GWTC-4.0 release](https://gwosc.org/GWTC-4.0/) | The latest major event catalog, for the optional extension. |
| [O4 notable events (including GW250114)](https://gwosc.org/o4_eventdata_docs/) | Data for recent high-profile events, for the optional extension. |

---

## 9. Report Structure

| Section | Content |
|---|---|
| **Abstract** | Objective, method, main results and conclusion in a few sentences |
| **Introduction** | Gravitational waves, the detectors and the chosen event |
| **Data** | Source, detectors, GPS interval, sampling rate and duration |
| **Methods** | Each processing step and why each choice was made |
| **Results** | Deliverable figures and measured values |
| **Comparison** | Your values against published values, in a table |
| **Discussion** | Noise, systematic effects and limitations |
| **References and Acknowledgements** | Papers, software and the GWOSC acknowledgement |

---

## 10. Getting Help

| Resource | Description |
|---|---|
| [Ask IGWN](https://ask.igwn.org/) | Official public forum for questions on gravitational-wave open data and software. |
| [ICTS GW Open Data Workshop](https://www.icts.res.in/discussion-meeting/GWODW2026) | In-person workshop hub at ICTS-TIFR, Bengaluru. Check for future editions. |

---

*Data provided by the Gravitational Wave Open Science Center (gwosc.org), a service of the LIGO Laboratory, the LIGO Scientific Collaboration, the Virgo Collaboration and KAGRA.*
