# Awesome Automotive CAE [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source tools, datasets, and references for **automotive CAE** — crash safety, structural FEA, NVH, CFD / aerodynamics, durability, optimization, and AI surrogates. Prefer durable official / project URLs.
>
> 自動車 CAE（衝突安全・構造解析・NVH・空力・耐久・最適化・AI サロゲート）のオープンソースツール、データセット、参考資料を集めたリストです。
>
> Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Contents

- [Crash & Explicit Dynamics](#crash--explicit-dynamics)
- [Structural FEA (Implicit)](#structural-fea-implicit)
- [NVH & Structural Dynamics](#nvh--structural-dynamics)
- [CFD & Aerodynamics](#cfd--aerodynamics)
- [Pre / Post-processing & Meshing](#pre--post-processing--meshing)
- [Result File Handling (Python)](#result-file-handling-python)
- [Human Body Models & Occupant Safety](#human-body-models--occupant-safety)
- [Optimization & MDO](#optimization--mdo)
- [AI Surrogates & Datasets](#ai-surrogates--datasets)
- [Vehicle Dynamics, EV & System Simulation](#vehicle-dynamics-ev--system-simulation)
- [Powertrain & Engine Dynamics](#powertrain--engine-dynamics)
- [HPC & Workflow](#hpc--workflow)
- [Commercial Reference (for context)](#commercial-reference-for-context)
- [Standards, Regulations & Communities](#standards-regulations--communities)
- [Japan](#japan)
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [License](#license)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

## Crash & Explicit Dynamics

- [OpenCourant](https://github.com/OpenCourant/OpenCourant) - Open-source (AGPL v3) explicit FE solver for crash, impact, and high-speed events; community continuation of OpenRadioss, forked from its last open-source code base after Siemens discontinued OpenRadioss and deleted its repository on 2026-10-01. Incubating at the Rocky Enterprise Software Foundation; site [opencourant.org](https://opencourant.org). ![](https://shvyac.github.io/b/OpenCourant/OpenCourant.svg)
- [Kratos Multiphysics](https://github.com/KratosMultiphysics/Kratos) - Multiphysics framework with structural mechanics and contact. ![](https://shvyac.github.io/b/KratosMultiphysics/Kratos.svg)
- [Public LS-DYNA Model Archive (CCSA, formerly NCAC)](https://www.ccsa.gmu.edu/models/) - Free full-vehicle FE models for crash simulation (e.g. 2010 Toyota Yaris, 2015 Toyota Camry, 2014 Chevrolet Silverado, 2018 Dodge Ram, 2020 Nissan Rogue). Check each model's terms before use.

## Structural FEA (Implicit)

- [Code_Aster](https://code-aster.org) - Large open-source structural / thermal solver (EDF).
- [CalculiX](https://www.calculix.de) - 3D structural FEA with Abaqus-like input format.
- [Elmer FEM](https://www.elmerfem.org) - Multiphysics FEM including structural, acoustics, and thermal.
- [FEniCS](https://fenicsproject.org) - Python / C++ platform for solving PDEs by FEM.
- [MOOSE](https://mooseframework.inl.gov) - Multiphysics object-oriented simulation environment.
- [pyLife](https://github.com/boschresearch/pylife) ![](https://shvyac.github.io/b/new.svg) - Python library for structural fatigue and durability analysis (stress/strain-life, rainflow counting, Miner's rule, material models) developed by Bosch Research. ![](https://shvyac.github.io/b/boschresearch/pylife.svg)

## NVH & Structural Dynamics

- [SDyPy](https://github.com/sdypy) - Structural dynamics in Python (experimental modal analysis, FRF, UFF I/O).
- Code_Aster and Elmer (above) support modal and harmonic response analysis.
- [pyva](https://pyva.eu) - Python toolbox for vibroacoustics: FEM, statistical energy analysis (SEA), and hybrid FEM/SEA.
- [pyFBS](https://gitlab.com/pyFBS/pyFBS) ![](https://shvyac.github.io/b/new.svg) - Python package for Frequency Based Substructuring (FBS) and Transfer Path Analysis (TPA) in experimental and hybrid structural dynamics.
- [Bempp-cl](https://bempp.com) - Python boundary element library for acoustics (Helmholtz), electrostatics, and electromagnetics; includes acoustics tutorials. [Source](https://github.com/bempp/bempp-cl). ![](https://shvyac.github.io/b/bempp/bempp-cl.svg)
- <!-- TODO: order analysis (no mature open-source library found; results were mostly MATLAB / commercial) -->

## CFD & Aerodynamics

- [OpenFOAM (openfoam.org)](https://openfoam.org) / [OpenFOAM (openfoam.com)](https://www.openfoam.com) - Open-source CFD toolbox; widely used for external vehicle aerodynamics.
- [SU2](https://su2code.github.io) - Multiphysics CFD and design optimization suite.
- [libAcoustics](https://github.com/unicfdlab/libAcoustics) - OpenFOAM function-object library for far-field aeroacoustic noise (Curle and Ffowcs Williams-Hawkings analogies, CFD-BEM coupling); branches for OpenFOAM v2112 and later. ![](https://shvyac.github.io/b/unicfdlab/libAcoustics.svg)
- [XLB](https://github.com/Autodesk/XLB) - Differentiable, GPU-accelerated 2D / 3D lattice Boltzmann library in Python (JAX, NVIDIA Warp, Neon backends) for flow simulation and physics-based ML (Apache-2.0). ![](https://shvyac.github.io/b/Autodesk/XLB.svg)
- <!-- TODO: thermal management, underhood -->

## Pre / Post-processing & Meshing

- [Gmsh](https://gmsh.info) - Mesh generator with built-in CAD engine.
- [SALOME](https://www.salome-platform.org) - Pre / post-processing platform, commonly paired with Code_Aster.
- [ParaView](https://www.paraview.org) - Scientific visualization and post-processing.
- [PrePoMax](https://prepomax.fs.um.si/) ![](https://shvyac.github.io/b/new.svg) - Open-source pre- and post-processor for the CalculiX FEM solver (GUI meshing, boundary conditions, and result visualization).
- [FreeCAD](https://www.freecad.org) - Parametric 3D CAD with FEM workbench.
- [meshio](https://github.com/nschloe/meshio) - Mesh file I/O across many formats. ![](https://shvyac.github.io/b/nschloe/meshio.svg)
- [PyVista](https://github.com/pyvista/pyvista) - Python interface to VTK for mesh analysis and plotting. ![](https://shvyac.github.io/b/pyvista/pyvista.svg)

## Result File Handling (Python)

- [lasso-python](https://github.com/open-lasso-python/lasso-python) - Python library for reading and processing LS-DYNA result data (e.g. d3plot). ![](https://shvyac.github.io/b/open-lasso-python/lasso-python.svg)
- [PyDyna](https://github.com/ansys/pydyna) - Python tooling for LS-DYNA keyword files and workflows. ![](https://shvyac.github.io/b/ansys/pydyna.svg)
- [pyNastran](https://github.com/SteveDoyle2/pyNastran) - Python interface for Nastran BDF / OP2 / OP4 files, with a viewer GUI. ![](https://shvyac.github.io/b/SteveDoyle2/pyNastran.svg)
- [pylife-odbclient](https://pypi.org/project/pylife-odbclient/) - Reads Abaqus ODB from Python 3 via the Abaqus Python engine. Note: ODB is not an open format, so an Abaqus installation is still required; no license-free reader was found.

## Human Body Models & Occupant Safety

- [THUMS (Toyota)](https://www.toyota.co.jp/thums/) - Total Human Model for Safety; availability and license terms apply.
- [VIVA+ Human Body Models](https://vivaplus.readthedocs.io/) - Open FE human body models (average female and male, seated and standing) under LGPL v3; hosted on the [OpenVT platform](https://openvt.eu).
- [Dynasaur](https://gitlab.com/VSI-TUGraz/Dynasaur) ![](https://shvyac.github.io/b/new.svg) - Open-source Python tool (TU Graz) for post-processing FE human body model (HBM) and ATD crash simulation outputs and calculating injury criteria.
- <!-- TODO: open dummy (ATD) models -->

## Optimization & MDO

- [OpenMDAO](https://openmdao.org) - Framework for multidisciplinary analysis and optimization.
- [pymoo](https://pymoo.org) - Multi-objective optimization in Python.
- [Optuna](https://optuna.org) - Hyperparameter / black-box optimization framework.
- [Swan (CIMNE)](https://github.com/SwanLab/Swan) - Topology optimization software in MATLAB for 2D / 3D problems with density or level-set design variables. ![](https://shvyac.github.io/b/SwanLab/Swan.svg)
- [TopOpt (Python)](https://github.com/zfergus/topopt/) - Python library for density-based topology optimization (SIMP, MMA); early-stage. ![](https://shvyac.github.io/b/zfergus/topopt.svg)
- [TopOpt.jl](https://github.com/JuliaTopOpt/TopOpt.jl) - Topology optimization package in Julia: truss and continuum domains, differentiable functions, interactive visualization. ![](https://shvyac.github.io/b/JuliaTopOpt/TopOpt.jl.svg)
- [GridapTopOpt.jl](https://github.com/zjwegert/GridapTopOpt.jl) - Scalable Julia toolbox for level-set topology optimization (distributed computing, automatic differentiation). ![](https://shvyac.github.io/b/zjwegert/GridapTopOpt.jl.svg)
- [FEniCS 55-line topology optimization](https://arxiv.org/abs/2012.08208) - Compact FEniCS implementation for 2D / 3D SIMP, with code.
- [FEniCS TopOpt Foam](https://github.com/diego-hayashi/fenics_topopt_foam) - Fluid topology optimization coupling OpenFOAM and FEniCS/dolfin-adjoint (relevant to thermal / flow-path design). ![](https://shvyac.github.io/b/diego-hayashi/fenics_topopt_foam.svg)

## AI Surrogates & Datasets

- [NVIDIA PhysicsNeMo](https://github.com/NVIDIA/physicsnemo) - Framework for physics-ML models (formerly Modulus). ![](https://shvyac.github.io/b/NVIDIA/physicsnemo.svg)
- [PhysicsNeMo crash example](https://github.com/NVIDIA/physicsnemo/tree/main/examples/structural_mechanics) - Crash-dynamics surrogates (MeshGraphNet, Transolver, GeoTransolver) with LS-DYNA data preprocessing; see also the paper [arXiv:2510.15201](https://arxiv.org/abs/2510.15201).
- [CarCrashNet](https://github.com/Mohamedelrefaie/CarCrashNet) - Open benchmark for data-driven structural crash simulation: 14,000+ bumper-beam impacts and 825 full-vehicle crashes (Neon, Yaris, Silverado), generated with an OpenRadioss workflow (OpenRadioss is now continued as OpenCourant). ![](https://shvyac.github.io/b/Mohamedelrefaie/CarCrashNet.svg)
- [SHIFT-Crash](https://huggingface.co/datasets/luminary-shift/SHIFT-Crash) - 5,000+ frontal crash simulations of a parametrically morphed 2010 Toyota Yaris (CC-BY-NC-4.0; access requires agreeing to share contact info).
- [DrivAerNet / DrivAerNet++](https://github.com/Mohamedelrefaie/DrivAerNet) - 8,000 car designs with CFD results for aerodynamic ML (NeurIPS 2024); about 39 TB, data license CC BY-NC 4.0 (non-commercial), code under MIT. ![](https://shvyac.github.io/b/Mohamedelrefaie/DrivAerNet.svg)
- [DrivAerML](https://huggingface.co/datasets/neashton/drivaerml) - High-fidelity scale-resolving CFD (OpenFOAM) of 500 morphed DrivAer notchback variants (484 public runs, about 31 TB) for road-car aerodynamics ML; CC BY-SA 4.0.
- [AhmedML](https://huggingface.co/datasets/neashton/ahmedml) ![](https://shvyac.github.io/b/new.svg) - High-fidelity CFD dataset of 500 geometric variations of the Ahmed car body for bluff-body aerodynamics ML (CC BY-SA 4.0).
- [WindsorML](https://huggingface.co/datasets/neashton/windsorml) ![](https://shvyac.github.io/b/new.svg) - High-fidelity GPU-native wall-modeled CFD dataset of 355 geometric variants of the Windsor body for external automotive aerodynamics ML (CC BY-SA 4.0).
- [PyDMD](https://github.com/PyDMD/PyDMD) ![](https://shvyac.github.io/b/new.svg) - Python library for Dynamic Mode Decomposition (DMD) and data-driven reduced-order modeling of fluid and structural dynamics. ![](https://shvyac.github.io/b/PyDMD/PyDMD.svg)
- <!-- TODO: occupant / pedestrian ML datasets -->

## Vehicle Dynamics, EV & System Simulation

- [OpenModelica](https://openmodelica.org) - Open-source Modelica environment for system-level simulation.
- [PyBaMM](https://pybamm.org) - Battery modelling in Python.
- [CARLA](https://carla.org) - Open-source driving simulator.
- [esmini](https://github.com/esmini/esmini) - OpenSCENARIO player. ![](https://shvyac.github.io/b/esmini/esmini.svg)
- [CommonRoad](https://commonroad.in.tum.de) - Benchmarks for motion planning of vehicles.
- [Project Chrono](https://github.com/projectchrono/chrono) - C++ multibody and multiphysics dynamics library (BSD-3-Clause); the Chrono::Vehicle module models wheeled and tracked vehicles, tires, suspensions, and terrain. ![](https://shvyac.github.io/b/projectchrono/chrono.svg)

## Powertrain & Engine Dynamics

- [OpenFOAM ICengines](https://github.com/OpenFOAM/ICengines) - Example cases for IC-engine CFD in OpenFOAM-dev: piston and valve motion with the `multiValveEngine` mesh mover and mesh-to-mesh mapping. ![](https://shvyac.github.io/b/OpenFOAM/ICengines.svg)
- [openTorsion](https://github.com/Aalto-Arotor/openTorsion) - Python library for torsional vibration of shaft lines (e.g. crankshafts): FE models, natural frequencies, mode shapes, forced response, and time-stepping. ![](https://shvyac.github.io/b/Aalto-Arotor/openTorsion.svg)
- [Slider-Crank](https://github.com/JAlcocerT/Slider-Crank) - Python notebooks and web apps (Streamlit / Dash) for slider-crank kinematics: piston position, offset effect, and connecting-rod angle over the crank cycle (GPL-3.0). ![](https://shvyac.github.io/b/JAlcocerT/Slider-Crank.svg)

## HPC & Workflow

- [OpenFOAM Slurm examples (Pawsey)](https://pawsey.atlassian.net/wiki/x/HFcYAw) - Example Slurm batch scripts for OpenFOAM, including pre / post-processing.
- [OpenFOAM official Apptainer image with site MPI on Slurm (CIQ)](https://ciq.com/blog/integrating-site-specific-mpi-with-an-openfoam-official-apptainer-image-on-slurm-managed-hpc-environments/) - Swapping in the site's OpenMPI so containerized OpenFOAM runs under Slurm.
- [HPC Wiki: SLURM](https://hpc-wiki.info/hpc/SLURM) - General Slurm job script patterns (OpenMP, MPI, job arrays) to adapt for CAE solvers.
- [CalculiX on multiple nodes (forum)](https://calculix.discourse.group/t/can-calculix-run-across-multiple-nodes/1316) - Discussion of CalculiX scaling: mainly multi-threaded, MPI use is limited.
- <!-- TODO: Slurm templates for OpenRadioss / Code_Aster (no solid public template found yet) -->
- <!-- TODO: simulation data management / PLM-lite, result databases -->

## Commercial Reference (for context)

Listed only to show common industry tooling; not endorsements.

- [Ansys LS-DYNA](https://lsdyna.ansys.com) - De facto standard explicit solver for crash.
- <!-- TODO: Altair HyperWorks / Radioss, MSC Nastran, Abaqus, Star-CCM+ — add official product pages -->

## Standards, Regulations & Communities

- [Euro NCAP](https://www.euroncap.com) - Vehicle safety assessment protocols.
- [NHTSA](https://www.nhtsa.gov) - U.S. vehicle safety regulation and crash test data.
- [NAFEMS](https://www.nafems.org) - Engineering simulation community and best practices.
- [ASAM](https://www.asam.net) - Simulation and testing standards (OpenDRIVE, OpenSCENARIO, etc.).

## Japan

- [JSAE (自動車技術会)](https://www.jsae.or.jp) - Society of Automotive Engineers of Japan.
- [FrontISTR](https://www.frontistr.com) - Japan-developed open-source large-scale parallel structural solver (static / dynamic, eigenvalue, frequency response, heat conduction), maintained by FrontISTR Commons; v6.0 released Oct 2026.
- [OpenCAE Society of Japan (オープンCAE学会)](https://www.opencae.or.jp/) ![](https://shvyac.github.io/b/new.svg) - Japanese open-source CAE community hosting annual symposiums, study groups, and Japanese-language resources for OpenFOAM, CalculiX, Code_Aster, and FrontISTR.
- <!-- TODO: JP-language resources, community events, domestic open-data -->

## Related Lists

Other awesome lists around automotive topics. None of them focuses on automotive CAE (crash, NVH, structural, aerodynamics); this list aims to fill that gap.

**Automotive software & electronics**
- [awesome-automotive](https://github.com/Marcin214/awesome-automotive) - Automotive engineering resources (AUTOSAR, CAN, CAPL, FlexRay). ![](https://shvyac.github.io/b/Marcin214/awesome-automotive.svg)
- [Awesome-Automotive (ajay-bhojani)](https://github.com/ajay-bhojani/Awesome-Automotive) - Tools, blogs, and sources for automotive engineering. ![](https://shvyac.github.io/b/ajay-bhojani/Awesome-Automotive.svg)
- [Awesome-Automotive-Electronics](https://github.com/Leohc92/Awesome-Automotive-Electronics) - Automotive electronic systems knowledge and software. ![](https://shvyac.github.io/b/Leohc92/Awesome-Automotive-Electronics.svg)
- [awesome-sdv](https://github.com/yzy-comfortuni/awesome-sdv) - Software-defined vehicle resources (AUTOSAR, Rust, DDS, SIL/HIL, OTA); Chinese / English. ![](https://shvyac.github.io/b/yzy-comfortuni/awesome-sdv.svg)

**Security & vehicle buses**
- [awesome-vehicle-security](https://github.com/jaredthecoder/awesome-vehicle-security) - Vehicle security and car hacking. ![](https://shvyac.github.io/b/jaredthecoder/awesome-vehicle-security.svg)
- [awesome-canbus](https://github.com/iDoka/awesome-canbus) - CAN bus tools, hardware, and resources. ![](https://shvyac.github.io/b/iDoka/awesome-canbus.svg)
- [awesome-automotive-can-id](https://github.com/iDoka/awesome-automotive-can-id) - CAN IDs and payloads for various car models. ![](https://shvyac.github.io/b/iDoka/awesome-automotive-can-id.svg)
- [awesome-linbus](https://github.com/iDoka/awesome-linbus) - LIN bus tools and resources. ![](https://shvyac.github.io/b/iDoka/awesome-linbus.svg)
- [awesome-automotive-security](https://github.com/hexsecs/awesome-automotive-security) - Automotive security. ![](https://shvyac.github.io/b/hexsecs/awesome-automotive-security.svg)
- [AwesomeSafetyAndSecurityForAuto](https://github.com/tengfeiwork/AwesomeSafetyAndSecurityForAuto) - Functional safety, SOTIF, and cybersecurity repositories. ![](https://shvyac.github.io/b/tengfeiwork/AwesomeSafetyAndSecurityForAuto.svg)

**Autonomous driving & robotics**
- [awesome-robotic-tooling](https://github.com/Ly0n/awesome-robotic-tooling) - Tooling for robotics and autonomous driving (ROS, lidar, SLAM). ![](https://shvyac.github.io/b/Ly0n/awesome-robotic-tooling.svg)
- [Awesome-Autonomous-Driving (autodriving-heart)](https://github.com/autodriving-heart/Awesome-Autonomous-Driving) - Autonomous driving resources. ![](https://shvyac.github.io/b/autodriving-heart/Awesome-Autonomous-Driving.svg)
- [Awesome-Autonomous-Driving (autonomousdrivingkr)](https://github.com/autonomousdrivingkr/Awesome-Autonomous-Driving) - Autonomous driving resources. ![](https://shvyac.github.io/b/autonomousdrivingkr/Awesome-Autonomous-Driving.svg)
- [awesome-end-to-end-autonomous-driving](https://github.com/opendilab/awesome-end-to-end-autonomous-driving) - End-to-end autonomous driving. ![](https://shvyac.github.io/b/opendilab/awesome-end-to-end-autonomous-driving.svg)
- [awesome-vla-for-ad](https://github.com/worldbench/awesome-vla-for-ad) - Vision-language-action models for autonomous driving. ![](https://shvyac.github.io/b/worldbench/awesome-vla-for-ad.svg)

**EV**
- [awesome-ev-charging](https://github.com/juherr/awesome-ev-charging) - Tools for electric vehicle charging. ![](https://shvyac.github.io/b/juherr/awesome-ev-charging.svg)

## Contributing

Pull requests welcome. Please:

1. Link to the official project page or repository (avoid blog mirrors).
2. Keep one line per entry: `[Name](URL) - Short description.` followed by badges when the entry is a GitHub repository (see the update rule below).
3. Prefer actively maintained projects; mark archived ones.
4. Keep entries alphabetical within a section where practical.

### Update Rule

Every entry that points to a GitHub repository carries a single [shvyac/b](https://github.com/shvyac/b) badge at the end of its line, showing stars, release date, and last commit.

```markdown
![](https://shvyac.github.io/b/OWNER/REPO.svg)
```

- Replace `OWNER/REPO` with the repository path. If the repository is not yet registered, append `OWNER/REPO` to [shvyac/b repos.txt](https://github.com/shvyac/b/blob/main/repos.txt), matching the case used in the README.
- The badge refreshes daily and shows the latest release date (UTC, YYYY/MM/DD). If the repository has no published release, the badge shows only stars and last commit.
- Entries added in the latest refresh carry a ![](https://shvyac.github.io/b/new.svg) badge right after the entry name; it is removed at the next refresh.
- **shvyac's awesome lists** entries are the exception: link and stars badge only, no description.
- Use the repository root, not a subdirectory link. Entries that only link to a subdirectory of a repository listed elsewhere get no badges.
- Entries not hosted on GitHub (project sites, other dataset hosts, papers, forums), organization-only links, and the Commercial Reference section get no badges.
- When reviewing entries, check the last-commit badge. Mark or remove entries that look inactive or are archived.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
