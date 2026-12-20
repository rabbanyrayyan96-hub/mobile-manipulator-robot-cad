# Mobile Manipulator Robot: Mechanical Design (CAD, FEA, Manufacturing)

Complete mechanical design package for a **mobile manipulator**: a mecanum-wheel mobile base with V-belt drive and suspension, carrying a robotic arm with a gripper. Covers 3D modelling, assemblies, engineering drawings, static stress analysis and manufacturing output (3D-print G-code and a CNC toolpath).

> Computer Aided Design final project, S1 Robotics and Artificial Intelligence, Universitas Airlangga (2025). Group project (Group 4).

![Technical drawing of the mobile manipulator robot](docs/images/technical-drawing-preview.png)

## Contents

| Folder | What is inside |
|---|---|
| `01_robot_design/` | Part and assembly models: arm and gripper, base, DC planetary gear motor, mecanum wheels, V-belt + grooved pulley + gear transmission, suspension and shock absorber |
| `02_technical_drawing/` | A2 sheets with parts list and orthographic/isometric views (PDF + DWG) for the full robot, base, manipulator, gripper, motor, mecanum wheel, V-belt drive and shock absorber |
| `03_stress_analysis/` | Static stress analysis reports (30 Nov 2025) for the base, shaft and suspension |
| `04_manufacturing_samples/` | Sample G-code for 3D-printed ABS parts, slicer screenshots and a CNC milling toolpath for the gripper base |

## Design highlights

- **Drive**: DC planetary gear brush motor (PZ22GR9120R-084B) driving mecanum wheels through a V-belt and gear stage
- **Suspension**: spring and shock-absorber assembly modelled in SolidWorks, shaft and suspension checked with FEA
- **Manipulator**: arm segments, base grip, fingers and fasteners modelled as separate parts and assembled
- **Manufacturing**: parts prepared for FDM printing in ABS and one part for CNC milling

## Tools and formats

| Format | Software |
|---|---|
| `.ipt`, `.iam` | Autodesk Inventor (parts, assemblies) |
| `.stp`, `.STEP` | Neutral CAD exchange, opens in most CAD tools |
| `.SLDPRT`, `.SLDASM` | SolidWorks (shock absorber) |
| `.dwg`, `.pdf` | Technical drawings |

To browse without Inventor, start with the PDFs in `02_technical_drawing/` and `03_stress_analysis/`, or import the `.stp` / `.STEP` files into any CAD viewer.

## What is not in the repo

Large solver output (mesh and result files, several hundred MB), the animation videos, Inventor `OldVersions/` backups and the two largest G-code files were left out to keep the repository light.

## My contribution

> TODO (Rayyan): state what you personally modelled/analysed (e.g. arm, base, FEA, drawings). Recruiters read this part first for group projects.
