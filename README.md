# JR Stauff

Mechanical engineer working in semiconductor equipment, with a focus on precision mechanism design and manufacturability.

On the side, I build software tools — mostly based on problems I've run into doing engineering work, or things I needed in my own life. The projects tend to combine hardware and software: CAD geometry processing, embedded systems, physical mechanisms with a software layer on top.

---

## Projects

**[Facet](https://facetquote.com) · [GitHub](https://github.com/Facet-Software/CNCDFMSupplier)**
DFM analysis and quoting tool for precision CNC job shops. Upload a STEP file, get a structured manufacturability report in under a minute — setups, hole inventory, thin walls, tooling constraints, DFM flags by severity. Optional engineering drawing parser adds tolerance extraction and GD&T callouts matched to geometry. Built in Python with OpenCASCADE; live at facetquote.com.

**[Intercom Guard](https://github.com/jrstauff2/Intercom-Guard)**
Automated door entry system for a NYC apartment with a legacy intercom and no wiring access. Two-axis servo mechanism (slider-crank + rack-and-pinion) physically presses the intercom buttons. Raspberry Pi listens for the buzz, runs a two-gate FFT detector to isolate the intercom frequency from ambient noise, and decodes a Morse-style pattern from the visitor's button presses before opening the door.

**[Tolerance Stack Tool](https://github.com/jrstauff2/Tolerance-Analysis)**
Interactive 3D tolerance stack analysis — load a STEP assembly, click faces to build a dimension chain, and get live worst-case, RSS, and modified RSS results. Replaces the manual CAD-reading and Excel workflow. Supports GD&T callouts, ISO 286 fastener fits, and angular error propagation via vector contributions.

---

## Skills

**Mechanical:** Precision mechanism design, tolerance analysis, GD&T, DFMA, FEA, Siemens NX, SolidWorks

**Software:** Python, OpenCASCADE, C, embedded systems, AI/LLM integration

**Fabrication:** CNC machining, 3D printing, electronics, microcontrollers
