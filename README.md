# Awesome AI for Manufacturing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> AI tools, MCP servers, open-source software, and datasets for the engineers who design, build, automate, and test physical products.

Find your discipline below. AI tools come first in each section, followed by the open-source software they build on or work with.

- `MCP` works with AI assistants such as Claude, ChatGPT, and Cursor through the Model Context Protocol.
- `Commercial` is a vendor's product rather than an open project. Free plans vary.

Maintained by Boltbird. Suggestions are welcome; see [how to contribute](CONTRIBUTING.md).

## Contents

- [Mechanical Design and CAD](#mechanical-design-and-cad)
  - [AI CAD Tools](#ai-cad-tools)
  - [Connect AI to Your CAD](#connect-ai-to-your-cad)
  - [CAD as Code](#cad-as-code)
- [Electronics and PCB Design](#electronics-and-pcb-design)
  - [AI PCB Tools](#ai-pcb-tools)
  - [EDA Software and Boards as Code](#eda-software-and-boards-as-code)
- [Simulation and Analysis](#simulation-and-analysis)
  - [Physics AI](#physics-ai)
  - [FEA, CFD and Rotordynamics Solvers](#fea-cfd-and-rotordynamics-solvers)
- [PLC, Controls and SCADA](#plc-controls-and-scada)
  - [AI for PLC Programming and Plant Data](#ai-for-plc-programming-and-plant-data)
  - [Runtimes, Protocols and HMI](#runtimes-protocols-and-hmi)
- [Test Benches and Instrument Control](#test-benches-and-instrument-control)
- [Production and Quality](#production-and-quality)
  - [Visual Inspection](#visual-inspection)
  - [CAM and Toolpaths](#cam-and-toolpaths)
  - [Planning, Inventory and Factory Data](#planning-inventory-and-factory-data)
- [Datasets and Benchmarks](#datasets-and-benchmarks)

## Mechanical Design and CAD

### AI CAD Tools

Describe, scan, or sketch a part and get editable geometry back.

- [Zoo Design Studio](https://zoo.dev/design-studio) `Commercial` - AI-native parametric CAD with sketching, KCL code, and Zookeeper, a built-in conversational CAD agent.
- [Leo AI](https://www.getleo.ai/) `Commercial` - AI engineering assistant for mechanical teams that reviews designs, finds parts, and generates CAD using industry standards and company PLM knowledge.
- [Adam](https://adam.new/copilot) `Commercial` - AI CAD copilot for mechanical engineers that creates and edits models inside professional CAD tools such as Onshape and Fusion.
- [CADAM](https://github.com/Adam-CAD/CADAM) - Open-source text-to-CAD web app that generates parametric OpenSCAD models from prompts.
- [MecAgent](https://mecagent.com/) `Commercial` - AI copilot for CAD software covering text-to-CAD, drawing-to-CAD, drawings, and automation in tools such as SOLIDWORKS and Inventor.
- [Backflip](https://www.backflip.ai/) `Commercial` - AI CAD copilot focused on turning scans, meshes, drawings, and photos into editable CAD.
- [text-to-cad](https://github.com/earthtojake/text-to-cad) - Agent plugin and CLI for designing physical products with AI, where the agent writes and runs Python CAD scripts.
- [mesh2cad](https://github.com/emirmrkaljevic/mesh2cad) `MCP` - Converts STL, OBJ, and PLY meshes of simple mechanical parts into STEP files and editable CadQuery, OpenSCAD, and FreeCAD scripts; also runs as an MCP server.
- [Intuition CAD](https://github.com/maxhersc/intuition-cad) `MCP` - Local MCP server that lets coding agents such as Claude Code, Cursor, and Codex design parametric parts and assemblies in a FreeCAD-based kernel, then measure, simulate, and check them; exports STEP, STL, and 3MF.
- [TellCAD](https://tellcad.com/) `Commercial` - AI parametric CAD in the browser from idea to buildable design, producing OpenCascade B-rep models with sliders, technical drawings, cut lists, STEP/3MF/DXF export, and collaborative drafts and releases.
- [Boltbird](https://boltbird.ai/) `MCP` `Commercial` - Drafts 3D models, wiring diagrams, and BOMs from a short brief. Made by the maintainers of this list.

### Connect AI to Your CAD

Let an assistant work inside the CAD program you already use.

- [FreeCAD MCP](https://github.com/neka-nat/freecad-mcp) `MCP` - MCP server that lets an AI assistant create and edit models in FreeCAD.
- [FreeCAD Robust MCP Server](https://github.com/spkane/freecad-addon-robust-mcp-server) `MCP` - FreeCAD addon and MCP server with 150+ tools for modeling, macros, and debugging.
- [SolidWorks Automation Skill](https://github.com/wzyn20051216/solidworks-automation-skill) `MCP` - AI skill and MCP toolkit for agent-driven SolidWorks desktop CAD automation.
- [Onshape MCP](https://github.com/hedless/onshape-mcp) `MCP` - MCP server for interacting with Onshape CAD documents through the Onshape API.
- [AutoCAD MCP](https://github.com/puran-water/autocad-mcp) `MCP` - MCP server for AutoCAD and AutoCAD LT on Windows, with a headless DXF backend, AutoLISP execution, and P&ID symbols.

### CAD as Code

Scriptable CAD suits AI agents, because code is something they can write, version, and check.

- [agentcad](https://github.com/jdilla1277/agentcad) `MCP` - CAD CLI and MCP server for AI agents that write build123d scripts and get back STEP files, renders, and validation results.
- [CadQuery](https://github.com/CadQuery/cadquery) - Python parametric CAD scripting framework built on Open CASCADE.
- [build123d](https://github.com/build123d/build123d) - Python CAD programming library with a builder-style API, popular as a target for AI-generated models.
- [OpenSCAD](https://github.com/openscad/openscad) - The programmer's solid 3D CAD modeler.
- [Arc](https://github.com/Archee-Studio/arc) `MCP` - Text language for mechanical parts that checks units, fits, and stated rules, then writes PDF, DXF, and DWG drawings, STEP files, and a parts list.
- [FreeCAD](https://github.com/FreeCAD/FreeCAD) - Free, open-source, cross-platform parametric 3D modeler with Python scripting.
- [Open CASCADE Technology (OCCT)](https://github.com/Open-Cascade-SAS/OCCT) - Open-source platform for 3D CAD, CAM, and CAE, and the geometry kernel under many open-source CAD tools.

## Electronics and PCB Design

### AI PCB Tools

Generate, route, or review a board, or connect an assistant to your EDA program.

- [Flux](https://www.flux.ai/p/eda) `Commercial` - AI electronics design platform for schematics, PCB layout, SPICE and thermal simulation, and firmware.
- [Quilter](https://www.quilter.ai/) `Commercial` - Physics-driven AI for PCB placement and routing.
- [Diode](https://diode.computer/) `Commercial` - AI-driven circuit board design and manufacturing, from design to delivery.
- [KiCad Happy](https://github.com/aklofas/kicad-happy) - KiCad design review for AI agents: schematics, layouts, Gerbers, EMC, SPICE, parts sourcing, and fab prep.
- [KiCAD MCP Server](https://github.com/mixelpixx/KiCAD-MCP-Server) `MCP` - MCP server that lets LLMs work with KiCad schematic and PCB projects.
- [EDA Agent](https://github.com/salitronic/eda-agent) `MCP` - MCP server that lets an AI drive a live Altium Designer session, and optionally KiCad or EasyEDA Pro.

### EDA Software and Boards as Code

- [KiCad](https://github.com/KiCad/kicad-source-mirror) - Free, open-source electronics design suite (GitHub mirror of the official GitLab repository).
- [atopile](https://github.com/atopile/atopile) - Design circuit boards with code, with reuse, validation, and version control.
- [tscircuit](https://github.com/tscircuit/tscircuit) - Create real electronics with TypeScript and React.
- [BetterSPICE](https://github.com/arwidcool/BetterSPICE) `MCP` - Free, open-source circuit simulator with a live voltage display; imports from KiCad, EasyEDA, and LTspice, and includes an MCP server so AI agents can check circuit behavior.

## Simulation and Analysis

### Physics AI

Learn from simulation data to predict results faster.

- [Neural Concept](https://www.neuralconcept.com/) `Commercial` - Engineering AI platform for predicting simulation results and accelerating design of complex products.
- [NVIDIA PhysicsNeMo](https://github.com/NVIDIA/physicsnemo) - Framework for building, training, and deploying physics-AI and neural surrogate models.
- [DeepXDE](https://github.com/lululxvi/deepxde) - Library for scientific machine learning and physics-informed neural networks.

### FEA, CFD and Rotordynamics Solvers

- [CalculiX](https://github.com/Dhondtguido/CalculiX) - Open-source three-dimensional finite element program for structural analysis.
- [OpenFOAM](https://github.com/OpenFOAM/OpenFOAM-dev) - Widely used open-source CFD toolbox (development repository).
- [ROSS](https://github.com/petrobras/ross) - Python library for rotordynamic analysis of rotating machinery.

## PLC, Controls and SCADA

### AI for PLC Programming and Plant Data

- [PLC Assist](https://www.plc-assist.com/) `Commercial` - AI coding agent for PLC programming that works with CODESYS and Beckhoff TwinCAT.
- [TIA Portal Openness MCP](https://github.com/bulaofen0036-coder/TIA_Portal_Openness_MCP) `MCP` - Drive Siemens TIA Portal (STEP 7, WinCC Unified) from an MCP client to create projects, generate PLC and HMI code, and compile.
- [TIA Portal MCP Workbench](https://github.com/asckye/TIA_Portal_MCP_Workbench) `MCP` - MCP server for Siemens PLC and HMI work across TIA Portal V14 SP1, V15.1, and V16 to V21, with write previews, approvals, and audit logs.
- [CODESYS MCP Toolkit](https://github.com/johannesPettersson80/codesys-mcp-toolkit) `MCP` - MCP server that lets an AI read, write, compile, and simulate Structured Text in CODESYS V3.5 projects.
- [OPCUA-MCP](https://github.com/IndustriAgents/OPCUA-MCP) `MCP` - Read OPC UA data from industrial systems with an AI agent; includes a local simulator.

### Runtimes, Protocols and HMI

- [OpenPLC Runtime](https://github.com/Autonomy-Logic/openplc-runtime) - Open-source IEC 61131-3 PLC runtime (v4).
- [opcua-asyncio](https://github.com/FreeOpcUa/opcua-asyncio) - OPC UA client and server library for Python.
- [FUXA](https://github.com/frangoteam/FUXA) - Web-based SCADA, HMI, and dashboard software for process visualization.

## Test Benches and Instrument Control

Automate instruments, run test stations, and log measurements.

- [Rigol MCP](https://github.com/erebusnz/rigol-mcp) `MCP` - Community MCP server for Rigol oscilloscopes over USB or Ethernet.
- [OpenHTF](https://github.com/google/openhtf) - Google's open-source hardware testing framework for manufacturing test stations.
- [PyVISA](https://github.com/pyvisa/pyvisa) - Python bindings for VISA to control measurement instruments.
- [PyMeasure](https://github.com/pymeasure/pymeasure) - Scientific measurement library for instruments, experiment procedures, and live plotting.
- [labgrid](https://github.com/labgrid-project/labgrid) - Embedded systems control library for development, testing, and hardware-in-the-loop setups.

## Production and Quality

### Visual Inspection

- [Anomalib](https://github.com/open-edge-platform/anomalib) - Anomaly detection library with state-of-the-art algorithms, widely used for visual defect inspection.
- [Awesome Industrial Anomaly Detection](https://github.com/M-3LAB/awesome-industrial-anomaly-detection) - Paper list and datasets for finding defects in industrial images.

### CAM and Toolpaths

- [OpenCAMLib](https://github.com/aewallin/opencamlib) - Library for generating 3D CNC toolpaths, with Python, Node.js, and C++ bindings.
- [Kiri:Moto](https://github.com/GridSpace/grid-apps) - Browser-based slicer and toolpath generator for 3D printing, CNC, and laser cutting.

### Planning, Inventory and Factory Data

- [frePPLe](https://github.com/frePPLe/frepple) - Open-source production scheduling, demand forecasting, and supply chain planning for manufacturers.
- [InvenTree](https://github.com/inventree/InvenTree) - Open-source inventory system for stock control and part tracking, with a REST API and plugins.
- [United Manufacturing Hub](https://github.com/united-manufacturing-hub/united-manufacturing-hub) - Open-source platform for collecting, contextualizing, and storing factory data in a Unified Namespace.

## Datasets and Benchmarks

Train or compare AI models for CAD and PCB design.

- [DeepCAD](https://github.com/rundiwu/DeepCAD) - Dataset and code for the ICCV 2021 paper on generative modeling of CAD command sequences.
- [ABC Dataset](https://github.com/deep-geometry/abc-dataset) - Large collection of CAD models for geometric deep learning.
- [Fusion 360 Gallery Dataset](https://github.com/AutodeskAILab/Fusion360GalleryDataset) - CAD models, construction sequences, and assembly data from Autodesk.
- [Text2CAD](https://github.com/SadilKhan/Text2CAD) - NeurIPS 2024 dataset and model for generating sequential CAD designs from beginner-to-expert text prompts.
- [PCB Gym](https://pcbgym.diode.computer/) - Benchmark from Diode that compares AI agents on PCB placement and routing across open hardware designs.

## Footnotes

Inclusion is not an endorsement, and listing a tool does not mean Boltbird is affiliated with its makers. Always validate AI-generated designs, code, and simulation results with a qualified engineer before using them on real hardware.
