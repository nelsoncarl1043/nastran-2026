<h1 align="center">Nastran 2026 - Finite Element Analysis Solver on Windows 10/11</h1>

<p align="center"><i>Nastran 2026 is a structural simulation program that lets engineers predict how parts and assemblies behave under load, heat, and vibration. It is used by aerospace and automotive teams who need to validate a design before anything is cut, cast, or welded.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-06b6d4?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Nastran 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://nelsoncarl1043.github.io/nastran-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Nastran 2026

Nastran 2026 is a finite element analysis solver for Windows, the current release of the Nastran line of structural simulation software. It solves linear and nonlinear static cases, extracts normal modes, runs dynamic response studies, and evaluates thermal and fatigue behavior in the same model. What sets it apart from general-purpose CAD-embedded solvers is its breadth of solution types under one input deck format, so a model built for a static run can be extended to modal or fatigue work without rebuilding it.

The program was built for structural engineers in aerospace and automotive programs, where models arrive as bulk data decks, CAD exports, or files inherited from a supplier. On Windows it runs as a solver with a pre and post processing front end, reads and writes standard Nastran input and output files, and sits alongside CAD, meshing, and results-viewing tools rather than replacing them. Existing decks and scripts from earlier releases generally carry forward with little change.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2 or later) |
| CPU | 4-core x86-64, SSE4.2 | 16-core x86-64 with AVX2 |
| RAM | 16 GB | 64 GB or more |
| GPU | DirectX 11 capable, 2 GB VRAM | Workstation GPU, 8 GB VRAM, current vendor driver |
| Storage | 20 GB free on an SSD | 100 GB free NVMe SSD for scratch and results |
| Solver scratch | Local disk path with write access | Dedicated NVMe volume sized at 10x model size |

## What It Does

* Solves linear static cases and reports displacement, stress, and reaction forces for each load step.
* Runs nonlinear static analysis with contact, large deflection, and material plasticity models.
* Extracts normal modes and natural frequencies from the mass and stiffness of the assembled model.
* Computes dynamic response to time-varying and frequency-domain loads, including transient and frequency response cases.
* Evaluates steady-state and transient thermal fields and maps them onto the structural mesh for thermal stress.
* Estimates fatigue life from cyclic load histories using stress-life and strain-life methods.
* Writes results to standard output files and punch files that downstream viewers and scripts can read.

## Why It's Useful

A part that looks fine in CAD can still crack in service, and the only cheap way to find out is to simulate it before committing to tooling. Nastran 2026 gives you that answer on your own workstation: you load a deck, pick the solution type, and get stress and displacement numbers that tell you whether the design holds. Without it, the same question goes to a physical test rig or an outside analysis group, which costs weeks and money.

Aerospace and automotive work also means inherited models. A deck written by a supplier or pulled from a program archive often has to run unchanged, and Nastran's input format is what those files were written in. Being able to open a ten-year-old bulk data file and get a modal or fatigue result from it saves the rebuild that a different solver would force.

Finally, thermal and fatigue work usually lives in separate tools, which means moving meshes and results between them by hand. Here the thermal field maps onto the structural mesh inside the same run, so a hot exhaust bracket or a cyclically loaded suspension arm can be checked end to end without exporting intermediate files.

## Getting Started

1. Run the Nastran 2026 installer and accept the default install path, then launch the program from the Start menu.
2. Open File > Preferences > Scratch and set the scratch directory to a fast local drive with plenty of free space.
3. Open File > Open and load a sample deck from the Examples folder, or import a CAD model if you are starting fresh.
4. In the Solution Type panel, choose Linear Static and press Solve to run your first case.
5. Open the Results tab and check that displacement and stress contours appear, which confirms the solver and scratch paths are working.

## Common Tasks

**Run a modal analysis on an assembly.** Open the model, set Solution Type to Normal Modes, request the first ten modes, and press Solve. The Results tab lists the natural frequencies and lets you animate each mode shape.

**Map a thermal field onto a structural model.** Load the thermal case and the structural case into the same job, then enable Thermal Load Mapping under Loads. The solver interpolates temperatures onto the structural mesh and includes thermal strain in the stress result.

**Estimate fatigue life from a load history.** Set Solution Type to Fatigue, load the cyclic history file, choose the stress-life method, and press Solve. The output reports damage and estimated cycles to failure per element.

**Check a nonlinear contact case.** Enable Nonlinear Static, define the contact pairs in the Connections panel, set load steps and convergence limits, then press Solve. The solver reports convergence per step so you can see where a model struggles.

## FAQ

### Can Nastran 2026 open decks written for older Nastran releases?
Yes. Standard bulk data and executive control decks from earlier releases load with little or no editing, and the program warns you about any cards it does not recognize.

### Does it run on a machine without a workstation GPU?
Yes. The solver runs on the CPU, and the GPU is used mainly for results display and post processing, so a DirectX 11 card is enough to get work done.

### Can I run several load cases in one job?
Yes. You can queue multiple subcases in a single deck and the solver processes them in sequence, writing results for each to the output file.

### Where does the solver write scratch files during a run?
Scratch files go to the directory set under File > Preferences > Scratch. Point it at a fast local drive, since a slow or network path will noticeably lengthen solve time.

## Notes

Nastran is a registered trademark of its respective owner. Nastran 2026 is distributed under the vendor's commercial license terms, and this page describes the Windows release for reference.