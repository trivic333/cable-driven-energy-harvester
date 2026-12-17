# Cable-Driven Electromagnetic Energy Harvester

**Independent Junior Design Project | EECE 4991 | University of Memphis | Fall 2026**

An experimental electromechanical energy harvester that converts a manual cable pull into electrical energy through a geared axial-flux permanent-magnet generator. The prototype demonstrates electromagnetic induction, AC-to-DC rectification, short-term capacitor storage, and generator-powered LED operation with Arduino-based voltage monitoring.

The project began as a leg-driven wearable energy harvester. The completed system is a **bench-supported, manually cable-driven proof of concept**; automatic cable retraction and a fully wearable enclosure remain future work.


## CAD Assembly Demonstration

[![Fusion 360 Assembly Timelapse](https://img.youtube.com/vi/sLw4KS0JmAw/hqdefault.jpg)](https://youtu.be/sLw4KS0JmAw)

*Click the image to watch the complete CAD assembly timelapse.*


## Project Highlights

| Feature | Implementation / Measured Result |
|---|---|
| Mechanical drive | Cable spool, HFL0822 one-way clutch, 80T/20T gear pair |
| Gear ratio | **4:1** rotational speed increase, physically verified |
| Generator | Axial-flux design, **24 neodymium magnets** in six alternating pole groups, **six stationary copper coils** |
| Winding | 30 AWG enameled copper wire, six series-aiding coils |
| AC output | **1.36 V RMS** at approximately **1,450 RPM** during direct drill-driven testing |
| Maximum measured load power | **15.74 mW** across a **33.34 Ω** resistor during direct drill-driven testing |
| Manual cable-pull result | **4.14 V** highest recorded capacitor voltage; approximately **18.85 mJ** stored in a **2,200 µF** capacitor |
| Output demonstration | Generator-powered LEDs, including operation with Arduino USB power disconnected |

**Measurement note:** The 15.74 mW result comes from a drill-driven AC resistive-load test, whereas the 4.14 V result is a peak capacitor-voltage observation during a manual cable pull. These are different operating conditions and should not be interpreted as a single continuous power rating.

## How It Works

1. **Mechanical input:** Pulling a Kevlar cable turns a spool and engages a one-way clutch.
2. **Speed increase:** An 80-tooth driving gear turns a 20-tooth driven gear, increasing generator shaft speed by a nominal factor of four.
3. **Electromagnetic induction:** The rotating magnet groups change magnetic flux through six stationary coils, generating alternating voltage.
4. **Power conditioning:** A four-diode Schottky bridge rectifies the AC waveform. A capacitor smooths the DC output and temporarily stores energy.
5. **Electrical load:** A DC-to-DC boost converter supplies LED branches when sufficient harvested energy is available.
6. **Monitoring and control:** An externally USB-powered Arduino Uno measures capacitor voltage, estimates stored energy, displays readings on a 16×2 LCD, and switches red/green LED indicators using NPN transistors.

The **Arduino is not powered by the generator** in the completed prototype. Its role is monitoring and control; the LEDs can be powered by harvested energy independently using bypass connections.

## Engineering Work

- Modeled and iteratively revised the generator rotor, six-coil stator, gear train, cable spool, bearing supports, clamping hubs, and spacers in **Autodesk Fusion 360**.
- Fabricated custom mechanical parts using **3D printing**, including revisions to improve shaft fit, bearing alignment, magnetic air gap, and gear engagement.
- Wound and electrically characterized six coils; investigated coil phasing, series connections, magnetic air gaps, and external resistive loads.
- Built and tested a **1N5817 Schottky bridge rectifier**, capacitor-storage circuit, boost-converter interface, and transistor-controlled LEDs.
- Used **oscilloscopes and digital multimeters** to measure waveforms, frequencies, winding resistances, load voltages, capacitor charging, and electrical power.
- Programmed the **Arduino Uno in C++** for voltage sensing, energy calculations, LCD output, and voltage-threshold indication.

## Selected Experimental Findings

- Increasing the connected winding count from one coil to six raised measured AC output from approximately **0.146 V RMS** to **1.360 V RMS**; rotational speed varied across the trials.
- Reducing the nominal magnetic air gap from **2 mm to 1 mm** raised single-coil RMS voltage from approximately **128 mV** to **164 mV** under similar test conditions.
- Full-wave rectification was confirmed by an output ripple frequency of approximately **145.69 Hz**, about twice the generator's fundamental AC frequency under the compared test conditions.
- Three manual cable-pull trials reached approximately **3.20 V, 3.40 V, and 3.90 V** at the storage capacitor. A separate test reached **4.14 V**.
- A wrist-assisted, weightlifting-style cable pull reached approximately **3 V**, providing a preliminary human-motion demonstration rather than a validated wearable system.

## Tools and Technologies

**Design and fabrication:** Autodesk Fusion 360, 3D printing, custom gear/rotor/stator assemblies  
**Electronics:** Arduino Uno R3, C++, 1N5817 Schottky diodes, PN2222 transistors, capacitors, boost converter, LCD  
**Testing:** Oscilloscope, digital multimeters, AC waveform analysis, resistive-load characterization

## Limitations and Future Work

The final prototype demonstrates the energy-conversion chain but is not a fully wearable or self-powered microcontroller system. Additional work would include:

- Integrating an automatic cable-retraction spring and wearable mounting arrangement.
- Characterizing pull force, cable displacement, generator RPM during manual pulls, and mechanical-to-electrical efficiency.
- Evaluating lower-loss energy-harvesting power management and a low-power microcontroller powered entirely by stored energy.
- Conducting repeatability, durability, and exercise-comfort tests under controlled conditions.

## Project Materials

CAD files, Arduino source code, electrical test figures, and demonstration media will be organized into this repository as they are prepared for public sharing.

---

**Project type:** Individual undergraduate electrical engineering design project.  
**Author:** Trinity Robertson, University of Memphis.
