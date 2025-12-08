# An Open-Source Simulator for Surface Plasmon Resonance and Lossy Mode Resonance Applications

## Description
We present our free, open-source simulator for **Surface Plasmon Resonance (SPR)** and **Lossy Mode Resonance (LMR)** applications, implemented in the **Python** language and integrated with a user-friendly and intuitive graphical interface.

---

## Features
* **Number of layers:** N layers;
* **Resonance:** LMR(a) and SPR(b);
* **Configurations:** Otto(a) and Kretschmann(b);
* **Interrogation Mode:** Angular Interrogation Mode(a) and Wavelength Interrogation Mode(b);
* **Language:** Python;
* **Required Libraries:** numpy, matplotlib, PyQt5, pandas, tabulate, qtrangeslider, scipy, sys.

---

## Obtained Parameters
* **Resonance curve**;
* **Resonance angle or Wavelength**;
* **Sensitivity**;
* **FWHM** (Full Width at Half Maximum);
* **QF** (Quality Factor);
* **DA** (Detection Accuracy).

---

## Flowchart

```mermaid
graph TD;

    A([Start Simulation]) --> B[Coupling using Prism];
    B --> C{Interrogation Mode};
    C -- AIM --> D["Insert Layers:<br>- Incidence Wavelength<br>- Thickness<br>- Material<br>- Refractive Index (if necessary)"];
    D --> F[Define Range of Incidence Angles<br> Define Polarization];
    C -- WIM --> E["Insert Layers:<br>- Thickness<br>- Material"];
    E --> G[Define Wavelength Range<br>Define Incidence Angle <br>Define Polarization];
    F --> H;
    G --> H[Execute Calculations:<br>- Resonance Point<br>- Sensitivity<br>- FWHM<br>- QF<br>- DA];
    H --> I[Display Graphics and Numerical Results];    
    I --> J((End));

    style A fill:#B0E0E6, stroke:#000000, stroke-width:2px, color:#000000
    style B fill:#B0E0E6, stroke:#000000, stroke-width:2px, color:#000000
    style C fill:#FFFFFF, stroke:#000000, stroke-width:2px, color:#000000
    style D fill:#B0E0E6, stroke:#000000, stroke-width:2px, color:#000000
    style E fill:#B0E0E6, stroke:#000000, stroke-width:2px, color:#000000
    style F fill:#B0E0E6, stroke:#000000, stroke-width:2px, color:#000000
    style G fill:#B0E0E6, stroke:#000000, stroke-width:2px, color:#000000
    style H fill:#B0E0E6, stroke:#000000, stroke-width:2px, color:#000000
    style I fill:#B0E0E6, stroke:#000000, stroke-width:2px, color:#000000
    style J fill:#4F4F4F, stroke:#000000, stroke-width:2px, color:#FFFFFF

```
