# CAD Portfolio — Abhishek J

**Abhishek J**, Mechanical CAD Designer, Bengaluru, India.

Contact: [LinkedIn](https://www.linkedin.com/in/abhishek-j-2549a3241)

The projects below are **CAD design studies** modelled in FreeCAD, with hand calculations, FEA where stated, and ASME Y14.5 drawing packages.

## Cryogenic Check Valve Assembly

DN15 bolted-flange, elastomer-free check valve for cryogenic service on a 77–300 K design basis, 50 bar design basis. Spring-loaded poppet with a PCTFE soft-seat insert, a guided stem retained by a DIN 472 ring, and a PTFE spring-energised static face seal. 32-piece assembly, 11 BOM line items.

- Calculated cracking pressure 0.51 bar at 77 K (0.44 bar at 300 K), from spring force over the controlled Ø18.0 seat lip.
- Checks: hand calculations, eight 1D tolerance stack-ups, and CAD interference checks.
- Drawing package: 9 sheets with GD&T, plus a full-open section sketch.

## 5 kN-Class Regeneratively Cooled Thrust Chamber

LOX/methane design basis, 30 bar (3.0 MPa) chamber pressure. Inconel 718 LPBF design with 36 axial cooling channels, counter-flow manifolds, a bolted injector plate and a 12-bolt flange. 53 instances, 6.72 kg nominal CAD mass.

- Structural check so far: one **cold, pressure-only CalculiX FEA** on the chamber body (3.0 MPa internal pressure, flange fixed) — peak von Mises stress 71.6 MPa, max deformation 0.0162 mm, axial reaction 5,271 N.
- Geometric checks: DfAM wall/rib/overhang limits, bolt clearance, zero interference overlaps across 53 solids, 36/36 channel connectivity.
- Future work: thermal analysis, coolant pressure-drop, bolt preload/joint analysis, and mesh-convergence study.
- Full detail in the engineering report below.

## Isogrid Payload Bracket

7075 aluminium L-bracket with isogrid pockets and twin gussets, designed to carry a 15 kg payload under assumed 12g axial / 6g lateral loads. Hand bolt-group calculations, three-density CalculiX FEA and modal analysis, ASME Y14.5 drawings. A one-page summary is included; the full drawing package is being regenerated after a design critique.

## Files

- `Cryogenic Check Valve Portfolio.pdf` — 3-page valve portfolio
- `Cryogenic Check Valve Drawing Package.pdf` — 9-sheet GD&T drawing package (Rev B)
- `Cryogenic Check Valve Full-Open Section Sketch.pdf` — full-open section sketch
- `Cryogenic Check Valve.FCStd` — valve FreeCAD model
- `5 kN Thrust Chamber Portfolio.pdf` — 3-page chamber portfolio
- `5 kN Thrust Chamber Engineering Report.pdf` — full engineering report
- `5 kN Thrust Chamber.FCStd` — chamber FreeCAD model
- `Isogrid Payload Bracket Summary.pdf` — one-page bracket summary
- `Isogrid Payload Bracket.FCStd` — bracket FreeCAD model
- `README.md` — this file


## F3-Style Electric Spaceframe

FreeCAD spaceframe design study for an F3-style electric car, with a 138 cm wheelbase.

- Structural assessment: mesh-converged FEM estimate. This is an engineering estimate for design study purposes, not a sign-off.
- `F3_EV.FCStd` — FreeCAD spaceframe model
- `F3_EV_Portfolio.pdf` — F3 EV portfolio
