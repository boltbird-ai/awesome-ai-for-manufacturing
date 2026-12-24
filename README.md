# Awesome AI for Manufacturing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of AI tools, MCP servers, open-source engineering software, and datasets for manufacturing teams: mechanical, electrical, controls, and test engineers, plus the leaders trying to keep up with all of it.

The list favors projects that are actively maintained, useful on real engineering work, and easy to try. Community contributions are welcome; see [Contributing](#contributing). Maintained by [Boltbird](https://boltbird.ai/).

## Contents

- [MCP Servers for CAD, EDA, Simulation and Manufacturing](#mcp-servers-for-cad-eda-simulation-and-manufacturing)
- [AI-Native CAD, Hardware Engineering and Agentic Tools](#ai-native-cad-hardware-engineering-and-agentic-tools)
- [Code-First and Open-Source CAD / Geometry Kernels](#code-first-and-open-source-cad--geometry-kernels)
- [Simulation, FEA, CFD and Physics AI](#simulation-fea-cfd-and-physics-ai)
- [PLC, Controls, SCADA and Factory Automation](#plc-controls-scada-and-factory-automation)
- [Test Benches, DAQ, Instrument Control and HIL](#test-benches-daq-instrument-control-and-hil)
- [EDA, BOM, DFM and Visual Quality Inspection](#eda-bom-dfm-and-visual-quality-inspection)
- [Benchmarks and Datasets for CAD / Manufacturing AI](#benchmarks-and-datasets-for-cad--manufacturing-ai)
- [Contributing](#contributing)

## MCP Servers for CAD, EDA, Simulation and Manufacturing

Model Context Protocol (MCP) servers let AI assistants such as Claude, ChatGPT, and Cursor drive engineering software directly.

- [FreeCAD MCP](https://github.com/neka-nat/freecad-mcp) - MCP server that lets an AI assistant create and edit models in FreeCAD.
- [FreeCAD Robust MCP Server](https://github.com/spkane/freecad-addon-robust-mcp-server) - FreeCAD addon and MCP server with 150+ tools for modeling, macros, and debugging.
- [KiCAD MCP Server](https://github.com/mixelpixx/KiCAD-MCP-Server) - MCP server that lets LLMs work with KiCad schematic and PCB projects.
- [SolidWorks Automation Skill](https://github.com/wzyn20051216/solidworks-automation-skill) - AI skill and MCP toolkit for agent-driven SolidWorks desktop CAD automation.
- [Onshape MCP](https://github.com/hedless/onshape-mcp) - MCP server for interacting with Onshape CAD documents through the Onshape API.
- [AutoCAD MCP](https://github.com/puran-water/autocad-mcp) - MCP server for AutoCAD and AutoCAD LT on Windows, with a headless DXF backend, AutoLISP execution, and P&ID symbols.
- [agentcad](https://github.com/jdilla1277/agentcad) - CAD CLI and MCP server for AI agents that write build123d scripts and get back STEP files, renders, and validation results.
- [mesh2cad](https://github.com/emirmrkaljevic/mesh2cad) - Converts STL, OBJ, and PLY meshes of simple mechanical parts into STEP files and editable CadQuery, OpenSCAD, and FreeCAD scripts; also runs as an MCP server.
- [EDA Agent](https://github.com/salitronic/eda-agent) - MCP server that lets an AI drive a live Altium Designer session, and optionally KiCad or EasyEDA Pro.
- [TIA Portal Openness MCP](https://github.com/bulaofen0036-coder/TIA_Portal_Openness_MCP) - Drive Siemens TIA Portal (STEP 7, WinCC Unified) from an MCP client to create projects, generate PLC and HMI code, and compile.
- [CODESYS MCP Toolkit](https://github.com/johannesPettersson80/codesys-mcp-toolkit) - MCP server that lets an AI read, write, compile, and simulate Structured Text in CODESYS V3.5 projects.
- [OPCUA-MCP](https://github.com/IndustriAgents/OPCUA-MCP) - Read OPC UA data from industrial systems with an AI agent; includes a local simulator.
- [Rigol MCP](https://github.com/erebusnz/rigol-mcp) - Community MCP server for Rigol oscilloscopes over USB or Ethernet.
- [Boltbird](https://boltbird.ai/) - Drafts 3D models, wiring diagrams, and BOMs from a short brief, with a hosted MCP server. Made by the maintainers of this list.

## AI-Native CAD, Hardware Engineering and Agentic Tools

Commercial and open-source tools that put AI at the center of mechanical or electrical design.

- [Zoo Design Studio](https://zoo.dev/design-studio) - AI-native parametric CAD with sketching, KCL code, and Zookeeper, a built-in conversational CAD agent.
- [Leo AI](https://www.getleo.ai/) - AI engineering assistant for mechanical teams that reviews designs, finds parts, and generates CAD using industry standards and company PLM knowledge.
- [Adam](https://adam.new/copilot) - AI CAD copilot for mechanical engineers that creates and edits models inside professional CAD tools such as Onshape and Fusion.
- [CADAM](https://github.com/Adam-CAD/CADAM) - Open-source text-to-CAD web app that generates parametric OpenSCAD models from prompts.
- [MecAgent](https://mecagent.com/) - AI copilot for CAD software covering text-to-CAD, drawing-to-CAD, drawings, and automation in tools such as SOLIDWORKS and Inventor.
- [Backflip](https://www.backflip.ai/) - AI CAD copilot focused on turning scans, meshes, drawings, and photos into editable CAD.
- [text-to-cad](https://github.com/earthtojake/text-to-cad) - Agent plugin and CLI for designing physical products with AI, where the agent writes and runs Python CAD scripts.
- [Flux](https://www.flux.ai/p/eda) - AI electronics design platform for schematics, PCB layout, SPICE and thermal simulation, and firmware.
- [Quilter](https://www.quilter.ai/) - Physics-driven AI for PCB placement and routing.
- [Diode](https://diode.computer/) - AI-driven circuit board design and manufacturing, from design to delivery.
- [Neural Concept](https://www.neuralconcept.com/) - Engineering AI platform for predicting simulation results and accelerating design of complex products.

## Code-First and Open-Source CAD / Geometry Kernels

Scriptable CAD is a natural fit for AI agents, because code is something LLMs can write, version, and check.

- [CadQuery](https://github.com/CadQuery/cadquery) - Python parametric CAD scripting framework built on Open CASCADE.
- [build123d](https://github.com/build123d/build123d) - Python CAD programming library with a builder-style API, popular as a target for AI-generated models.
- [OpenSCAD](https://github.com/openscad/openscad) - The programmer's solid 3D CAD modeler.
- [FreeCAD](https://github.com/FreeCAD/FreeCAD) - Free, open-source, cross-platform parametric 3D modeler with Python scripting.
- [Open CASCADE Technology (OCCT)](https://github.com/Open-Cascade-SAS/OCCT) - Open-source platform for 3D CAD, CAM, and CAE, and the geometry kernel under many open-source CAD tools.

## Simulation, FEA, CFD and Physics AI

- [CalculiX](https://github.com/Dhondtguido/CalculiX) - Open-source three-dimensional finite element program for structural analysis.
- [OpenFOAM](https://github.com/OpenFOAM/OpenFOAM-dev) - Widely used open-source CFD toolbox (development repository).
- [NVIDIA PhysicsNeMo](https://github.com/NVIDIA/physicsnemo) - Framework for building, training, and deploying physics-AI and neural surrogate models.
- [DeepXDE](https://github.com/lululxvi/deepxde) - Library for scientific machine learning and physics-informed neural networks.
- [ROSS](https://github.com/petrobras/ross) - Python library for rotordynamic analysis of rotating machinery.

## PLC, Controls, SCADA and Factory Automation

- [OpenPLC Runtime](https://github.com/Autonomy-Logic/openplc-runtime) - Open-source IEC 61131-3 PLC runtime (v4).
- [opcua-asyncio](https://github.com/FreeOpcUa/opcua-asyncio) - OPC UA client and server library for Python.
- [FUXA](https://github.com/frangoteam/FUXA) - Web-based SCADA, HMI, and dashboard software for process visualization.
- [PLC Assist](https://www.plc-assist.com/) - AI coding agent for PLC programming that works with CODESYS and Beckhoff TwinCAT.

## Test Benches, DAQ, Instrument Control and HIL

- [OpenHTF](https://github.com/google/openhtf) - Google's open-source hardware testing framework for manufacturing test stations.
- [PyVISA](https://github.com/pyvisa/pyvisa) - Python bindings for VISA to control measurement instruments.
- [PyMeasure](https://github.com/pymeasure/pymeasure) - Scientific measurement library for instruments, experiment procedures, and live plotting.
- [labgrid](https://github.com/labgrid-project/labgrid) - Embedded systems control library for development, testing, and hardware-in-the-loop setups.

## EDA, BOM, DFM and Visual Quality Inspection

- [KiCad](https://github.com/KiCad/kicad-source-mirror) - Free, open-source electronics design suite (GitHub mirror of the official GitLab repository).
- [atopile](https://github.com/atopile/atopile) - Design circuit boards with code, with reuse, validation, and version control.
- [tscircuit](https://github.com/tscircuit/tscircuit) - Create real electronics with TypeScript and React.
- [KiCad Happy](https://github.com/aklofas/kicad-happy) - KiCad design review for AI agents: schematics, layouts, Gerbers, EMC, SPICE, parts sourcing, and fab prep.
- [Anomalib](https://github.com/open-edge-platform/anomalib) - Anomaly detection library with state-of-the-art algorithms, widely used for visual defect inspection.

## Benchmarks and Datasets for CAD / Manufacturing AI

- [DeepCAD](https://github.com/rundiwu/DeepCAD) - Dataset and code for the ICCV 2021 paper on generative modeling of CAD command sequences.
- [ABC Dataset](https://github.com/deep-geometry/abc-dataset) - Large collection of CAD models for geometric deep learning.
- [Fusion 360 Gallery Dataset](https://github.com/AutodeskAILab/Fusion360GalleryDataset) - CAD models, construction sequences, and assembly data from Autodesk.
- [Text2CAD](https://github.com/SadilKhan/Text2CAD) - NeurIPS 2024 dataset and model for generating sequential CAD designs from beginner-to-expert text prompts.
- [PCB Gym](https://pcbgym.diode.computer/) - Benchmark from Diode that compares AI agents on PCB placement and routing across open hardware designs.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

Inclusion is not an endorsement, and listing a tool does not mean Boltbird is affiliated with its makers. Always validate AI-generated designs, code, and simulation results with a qualified engineer before using them on real hardware.
