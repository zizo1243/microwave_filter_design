# Cylindrical Resonant Waveguide / Cavity Filter — CST Study

A 3D electromagnetic simulation study of a resonant microwave filter structure using **CST Studio Suite**. The repository contains several CST model files, geometry screenshots, and S-parameter sweeps covering multiple frequency ranges.

> **Scope note:** This documentation is based on the CST screenshots and files currently included in this repository. The screenshots show a cylindrical resonant enclosure with lateral cylindrical sections/ports and internal features visible in cutaway views. Exact material properties, port definitions, solver settings, boundary conditions, and dimensional values are not stated where they are not readable from the available files.

---

## 1. Model Geometry

### External view

The external CST view shows the cylindrical enclosure and lateral cylindrical sections connected to the resonant body.

![CST external model view](filter%202D%20plane%20view.png)

### Internal cutaway

The cutaway view exposes the internal structure of the enclosure, including the upper and lower internal features and the lateral insertion/connection visible in the model.

![CST internal cutaway view](finalfilter2_2d.png)

The uploaded annotated geometry image labels three dimensions/parameters as **b1**, **h1**, and **lin**. Their numerical values are not legible in the current screenshot, so they are intentionally not guessed here. Add the exact dimensions from the CST parameter list before using this page as a fabrication specification.

| Parameter label in annotated view | Description | Value |
|---|---|---|
| `b1` | Internal geometry dimension marked in the cutaway | To be confirmed from CST |
| `h1` | Internal geometry height marked in the cutaway | To be confirmed from CST |
| `lin` | Lateral insertion/length dimension marked in the cutaway | To be confirmed from CST |

## 2. CST Project Files

The repository contains three CST project files:

| File | Notes |
|---|---|
| `Resonant_WaveGuide.cst` | CST model named for the resonant waveguide study |
| `orthogonalfeeding_eign.cst` | Additional CST model variant; the filename refers to orthogonal feeding / eigenmode work |
| `paper_filter.cst` | Additional filter model variant |

The CST files are binary project files and cannot be meaningfully inspected as plain text in this README. Open each file in CST Studio Suite to verify its geometry, solver type, port setup, material assignment, and boundary conditions. The current repository does not explicitly map every exported S-parameter plot to one of these three model files.

## 3. S-Parameter Results

The supplied plots use the following traces:

- **S11 (red):** input reflection coefficient magnitude in dB.
- **S21 (green):** forward transmission coefficient magnitude in dB.

These plots help identify resonant behaviour, matching conditions, transmission regions, and rejection features. The repository contains three sweeps with different frequency spans; they are documented separately below because the screenshots do not identify the exact CST model/parameter set that generated each one.

### Sweep A — 1.0 to 4.5 GHz

![S-parameter sweep from 1 to 4.5 GHz](firstfinalresults.png)

This sweep shows multiple sharp S11 minima and corresponding S21 features across the plotted range. The response is multi-resonant rather than a single isolated resonance in this displayed span. Exact resonance frequencies, bandwidths, and insertion-loss values should be extracted from CST markers or exported data rather than estimated from the screenshot.

### Sweep B — 1.0 to 4.0 GHz

![S-parameter sweep from 1 to 4 GHz](final_results2.png)

In this plotted result, S21 rises toward a high-transmission region around approximately **2.6–2.9 GHz** and exhibits a deep transmission-rejection feature around approximately **3.65–3.7 GHz**. The S11 trace also shows two pronounced minima around the high-transmission region. These frequency values are approximate visual readings from the graph, not marker-exported specifications.

### Wideband sweep — 0 to 8 GHz

![Wideband S-parameter response from 0 to 8 GHz](response%20of%20the%20filter.png)

The wideband plot shows additional resonant features outside the narrower sweeps. It is useful as an overview of the structure's response over a wider frequency range, but the exact operating band and all resonant frequencies should be identified from CST marker data.

## 4. What Should Be Extracted for a Complete Filter Specification

The plots are useful for visual interpretation, but a recruiter or RF engineer will expect numerical specifications. The following values should be obtained from CST using markers or exported Touchstone data:

| Metric | What to record |
|---|---|
| Design / centre frequency | Exact target and simulated centre frequency |
| S11 at centre frequency | Input matching at the intended operating frequency |
| S21 at centre frequency | Transmission / insertion loss |
| -3 dB bandwidth | Lower and upper band edges using a stated reference level |
| Return-loss bandwidth | Frequency range where S11 meets the chosen criterion (for example, below -10 dB) |
| Stopband attenuation | Minimum S21 in the stopband and its frequency interval |
| Port impedance | Reference impedance used for the S-parameter simulation |
| Solver and boundaries | CST solver type, boundary conditions, and port configuration |

**Important:** Do not call the approximate visual frequency interval a specified passband until the target band, passband criterion, and CST marker values are confirmed. Likewise, the screenshots alone do not establish the filter's measured performance; they are simulation plots.

## 5. Tools and Engineering Topics

- CST Studio Suite
- 3D electromagnetic modelling
- Resonant microwave structures
- Waveguide / cavity filter analysis
- S-parameter interpretation
- Input matching (S11)
- Forward transmission (S21)
- Resonance and stopband behaviour

## 6. Repository Contents

- `Resonant_WaveGuide.cst`
- `orthogonalfeeding_eign.cst`
- `paper_filter.cst`
- Geometry screenshots and S-parameter result plots (PNG)

## 7. Suggested Next Validation Steps

1. Confirm which CST file produced each S-parameter sweep.
2. Record the exact values of `b1`, `h1`, and `lin` from the CST parameter table.
3. Export the final S11 and S21 data as a Touchstone `.s2p` file or CSV.
4. Add marker values for centre frequency, -3 dB bandwidth, return loss, insertion loss, and stopband attenuation.
5. State whether the final result is from an Eigenmode or frequency-domain / transient driven-port simulation, as appropriate.

---

**Author:** Ziad Ahmed Fergany  
**Focus:** RF & Microwave Engineering · Resonant Structures · CST Simulation
