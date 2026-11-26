# Cylindrical Resonant Microwave Filter — CST Studio Suite

A 3D electromagnetic modelling and S-parameter simulation study of a cylindrical resonant microwave structure. The CST models and screenshots in this repository show a cylindrical enclosure, lateral cylindrical coupling/port sections, and internal features visible in cutaway views.

> **Documentation scope:** This page is based on the CST project filenames, the geometry screenshots, and the S-parameter magnitude plots currently available in the repository and supplied for documentation. Where the exact dimensions, solver setup, material assignments, or port definitions are not visible, they are marked as items to confirm in CST rather than guessed.

---

## 1. Geometry and Model Views

### External model

The external view shows the cylindrical resonant body and a lateral cylindrical connection.

![External CST model view](filter%202D%20plane%20view.png)

### Internal cutaway

The cutaway view reveals internal structures near the upper and lower regions of the cylindrical body, together with the lateral connection extending into the resonant volume.

![Internal cutaway of the CST model](finalfilter2_2d.png)

The additional screenshots supplied for this project include an isometric view and top/cutting-plane views. Together, these help explain the 3D arrangement of the enclosure and the internal coupling features.

### Geometry parameters

An annotated cutaway screenshot supplied with the project marks three geometric parameters:

| Label in annotated screenshot | What is visibly indicated | Numerical value |
|---|---|---|
| `b1` | Width/length across the upper internal feature | To be read from the CST parameter list |
| `h1` | Height of the upper internal feature | To be read from the CST parameter list |
| `lin` | Length of the internal lateral insertion/probe | To be read from the CST parameter list |

The annotated screenshot does not show numerical values clearly enough to reproduce them. Please use the parameter list in the corresponding CST model as the source of truth before treating this as a dimensioned design.

---

## 2. CST Model Files

Three CST project files are included:

| File | Repository description |
|---|---|
| `Resonant_WaveGuide.cst` | Resonant waveguide model |
| `orthogonalfeeding_eign.cst` | Additional model variant; the filename identifies an orthogonal-feeding / eigenmode study |
| `paper_filter.cst` | Additional filter model variant |

These are native CST project files. Their binary contents are not rendered as readable source code on GitHub. Open each file in CST Studio Suite to inspect the exact geometry, materials, excitation/port definitions, boundary conditions, mesh, and solver configuration.

**Model-to-plot mapping is not yet explicit in the repository.** The plots below should therefore be treated as separate result sets until the CST project and simulation run that generated each plot are identified.

---

## 3. S-Parameter Results

The supplied CST plots show the magnitude of two S-parameters in dB:

- **S11 (red):** input reflection coefficient. Lower values indicate less reflected power at the input.
- **S21 (green):** forward transmission coefficient. Values closer to 0 dB indicate greater transmission; deep negative notches indicate strong attenuation at those frequencies.

The screenshots show several resonant features across the swept frequency ranges. They are useful for understanding the simulated response, but the exact passband boundaries and filter specifications should be taken from CST marker values or exported data.

### Result set A — 1.0 to 4.5 GHz

![S-parameter magnitude sweep from 1 to 4.5 GHz](firstfinalresults.png)

This sweep shows multiple minima in S11 and S21 rather than one isolated resonance. The green S21 trace has pronounced attenuation features around the lower-to-mid portion of the sweep, while the red S11 trace shows several sharp matching minima at higher frequencies.

### Result set B — wideband sweep, 0 to 8 GHz

![Wideband S-parameter magnitude sweep from 0 to 8 GHz](response%20of%20the%20filter.png)

The wideband result shows additional resonant behaviour over a broader frequency span. Several narrow S11 and S21 features appear above 3 GHz, indicating that the structure's response is frequency-dependent over multiple regions.

### How to interpret these plots correctly

The supplied images are magnitude plots only. They do not, by themselves, provide enough information to state a verified centre frequency, 3 dB bandwidth, insertion loss, return-loss bandwidth, or stopband attenuation. In particular:

- Do not read every deep S11 minimum as a passband; S11 describes input matching, not transmission.
- Use S21 to identify transmission and attenuation regions.
- Define the intended passband and reference level before calculating bandwidth.
- Extract marker values or export the CST data to CSV / Touchstone for precise numerical reporting.

---

## 4. Performance Data to Add for a Complete Engineering Specification

The project will be substantially stronger when the final design is summarized with a small, reproducible performance table.

| Parameter | Required information | Source in CST |
|---|---|---|
| Intended operating band | Target centre frequency and application | Design specification |
| Simulated centre frequency | Exact frequency of the intended transmission band | S21 marker |
| S11 at centre frequency | Input matching at the target frequency | S11 marker |
| S21 at centre frequency | Transmission / insertion loss | S21 marker |
| Return-loss bandwidth | Frequency interval meeting the selected S11 limit (for example, -10 dB) | S11 trace / markers |
| 3 dB bandwidth | Lower and upper edges using a clearly stated reference level | S21 trace / markers |
| Stopband attenuation | Minimum S21 and frequency interval in the rejection region | S21 trace / markers |
| Port impedance | Reference impedance used for the S-parameter calculation | Port settings |
| Simulation setup | Solver type, boundary conditions, mesh and port definitions | CST solver and boundary settings |
| Geometry | Numerical values for b1, h1, lin and all other design parameters | CST parameter list |

Once these values are available, the README can state actual filter performance rather than qualitative observations from screenshots.

---

## 5. Engineering Workflow Represented

Based on the files and screenshots, this repository demonstrates work involving:

1. **3D electromagnetic model construction** of a cylindrical resonant structure in CST Studio Suite.
2. **Internal geometry and coupling-feature definition**, including cutaway inspection of the resonant volume.
3. **Model variants**, represented by the multiple CST project files.
4. **Frequency-domain response evaluation** using S11 and S21 magnitude plots over narrow and wide frequency sweeps.
5. **Resonance and transmission analysis**, identifying frequency regions that require further marker-based characterization.

---

## 6. Tools and Topics

- CST Studio Suite
- 3D electromagnetic simulation
- Resonant microwave structures
- Cylindrical cavity / waveguide-type filter modelling
- S-parameter analysis
- Input reflection (S11)
- Forward transmission (S21)
- Resonance and rejection behaviour
- Parametric geometry and model comparison

---

## 7. Reproducibility and Next Steps

To make the results independently reviewable:

1. Identify which of the three CST files generated each S-parameter plot.
2. Record the exact numerical values of `b1`, `h1`, and `lin` from CST.
3. Export the final S11 and S21 traces as CSV or Touchstone `.s2p`.
4. Add markers at the intended centre frequency, passband edges, and stopband regions.
5. Record the solver type, port setup, reference impedance, material properties, and boundary conditions.
6. Clearly label preliminary and final model variants so the evolution of the design is easy to follow.

---

**Author:** Ziad Ahmed Fergany  
**Technical focus:** RF & Microwave Engineering · Resonant Structures · CST Electromagnetic Simulation
