# CAD Portfolio — Abhishek J

**Abhishek J**, Bengaluru, India.
B.Tech Mechanical Engineering, Christ University, Kengeri, Bengaluru (first year completed; currently on a gap year).

Contact: abhi7671900@gmail.com · [LinkedIn](https://www.linkedin.com/in/abhishek-j-2549a3241)

Both projects below are **CAD design studies** modelled in FreeCAD. Neither has been built or tested, and neither is flight-qualified hardware.

## Cryogenic Check Valve Assembly

DN15 bolted-flange, elastomer-free check valve for cryogenic service on a 90–300 K design basis, 50 bar design basis. Spring-loaded poppet with a PCTFE soft-seat insert and a PTFE spring-energised static face seal. 30-piece assembly, 9 part numbers.

- Calculated cracking pressure ~0.42 bar (spring force over the Ø16 port area; not measured). The effective seat-contact area is larger, so the actual value may be lower — about 0.27 bar at Ø20 effective. This is an open Rev B item; no target is claimed as met.
- **No FEA was performed on the valve.** Checks were hand calculations, tolerance stack-ups and interference checks (0 overlaps found, closed and full-open).
- Oxygen-compatibility and cleanliness assessment for LOX service has not been done; it is an open item before any such use.
- Not built, not tested.

## 5 kN-Class Regeneratively Cooled Thrust Chamber

LOX/methane design basis, 30 bar (3.0 MPa) chamber pressure. Inconel 718 LPBF design with 36 axial cooling channels, counter-flow manifolds, a bolted injector plate and a 12-bolt flange. 53 instances, 6.72 kg.

- Structural check so far: one **cold, pressure-only CalculiX FEA** on the chamber body (3.0 MPa internal pressure, flange fixed) — peak von Mises stress 71.6 MPa, max deformation 0.0162 mm, axial reaction 5,271 N.
- **Thermal analysis has not been done**: no hot-wall temperature, coolant pressure-drop, bolt preload/joint analysis, or mesh-convergence study yet.
- Not built, not printed, not hot-fired.

## Files

- `Cryogenic Check Valve Portfolio.pdf` — 3-page valve portfolio
- `Cryogenic Check Valve.FCStd` — valve FreeCAD model
- `5 kN Thrust Chamber Portfolio.pdf` — 3-page chamber portfolio
- `5 kN Thrust Chamber.FCStd` — chamber FreeCAD model
- `README.md` — this file
