# OSHE Modular Gantry Toolhead Platform

## Overview

The OSHE Modular Gantry Toolhead Platform is an extension of the existing OSHE Pick-and-Place machine. It provides standardized interfaces for interchangeable toolheads and application-specific work surfaces, allowing the existing gantry to support different applications with minimal modifications.

Rather than building a new machine, the team chose to reuse the existing gantry and motion control system to focus development on modular interfaces.

## Mechanical and Electrical Interfaces

The mechanical interface consists of an Interface Plate and a Toolhead Template. The Interface Plate maintains the existing Z-axis mounting geometry, while the template provides a common starting point for custom toolheads. Toolheads can be removed and reinstalled without permanent modification to the machine.

The electrical interface uses labeled, individually reconnectable wires routed through the existing braided cable sleeve. Toolhead designers select compatible power, sensor and actuator connections based on the requirements of their application.

## Fall 2026 Progress

- Adapted the existing Pick-and-Place toolhead to the standardized interface.
- Developed and demonstrated a pen plotter toolhead.
- Developed a removable work-surface interface.
- Developed mechanical and electrical interface documentation, CAD models and software guidance.

## Engineering Constraints

- **Mechanical compatibility:** Preserve the four M2 mounting holes, Z-axis rail groove and belt attachment features on the Interface Plate, and the mating geometry of the Toolhead Template. The current plate is 12.5 mm thick and the template is 4 mm thick.
- **Clearance and loading:** Check the complete motion envelope for interference with the frame, work surface and wiring. Toolhead mass, stiffness and operating loads must be compatible with the existing gantry. Maximum allowable loads still require validation.
- **Repeatability:** Toolheads must be removable and reinstallable without permanent modifications. Positional offsets must be checked and calibrated as needed. Semester acceptance targets included two consecutive swap cycles and a work-surface swap within ten minutes with power off; quantitative results should be retained before claiming verified performance.
- **Electrical compatibility:** Verify available Octopus Pro V1.1 connections, operating voltages, current ratings and signal levels. Use appropriately rated wiring, drivers or external supplies where required. Label connections and provide sufficient cable clearance and strain relief.
- **Materials and manufacturing:** The current Interface Plate and Toolhead Template are printed in PLA and use common fasteners and M3 heat-set inserts. Material and manufacturing methods must be appropriate for the expected loads, temperature and durability of each application.
- **Safety:** Evaluate application-specific hazards, moving components, electrical connections and potential interference before operating a new toolhead. Disconnect power before changing electrical connections.

## Project Documentation

The [Toolhead Design Guide](OSHE_Toolhead_Guide/) provides mechanical mounting requirements, electrical considerations and software guidance for developing compatible toolheads. The repository also contains CAD models and supporting design files.

## Future Development

Future work should focus on measuring mounting repeatability, establishing allowable toolhead loads, documenting swap-time trials and validating safety and electrical compatibility for additional applications. Additional toolheads can be developed using the standardized template.

## Project Goal

The goal is to create an adaptable, open-source platform that makes it easier to design, develop and use different tools with the existing OSHE Pick-and-Place machine.
