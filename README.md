# UAV-Mounted Manipulator Design

[简体中文](README_CN.md)

**Technical stack** · SolidWorks, Python, PowerShell

## Project Overview

SolidWorks assembly variants, actuator packaging, forward kinematics and engineering review records.

## System Architecture

```mermaid
flowchart LR
    A["Joint axes and packaging"]
    B["Versioned CAD assemblies"]
    C["Kinematic and interference checks"]
    D["Version-specific review"]
    A --> B --> C --> D
```


## Mathematical Modeling

$$
{}^0T_n(q)=\prod_{i=1}^{n}{}^{i-1}T_i(q_i)
$$

## Algorithms and Implementation

Geometry and joint axes drive kinematic sampling. CAD variants carry version-specific mass, torque, tolerance and interference reports.

## Experimental or Simulation Results

V5 Layout R3 Integration 02 records zero interference over 45 poses and 39 path samples and an estimated 1.840635 kg. The separate UAV 5R nominal prototype has a recorded 25 interference pairs in its audit. Neither establishes flight or manufacturing readiness.



## Repository Structure

This public edition includes bilingual technical notes and a system diagram. The setup section describes the historical engineering environment and entry points.

## Installation and Usage

SolidWorks and version-specific automation environments. Use the matching version folder and inspect assembly references before opening. No CAD automation or hardware was run during portfolio assembly.

## References and Attribution

V5/Layout_R3_Integration_02/REVIEW.md and the separate UAV 5R nominal interference report.

Manufacturer CAD, research designs, automation provenance and assembly previews require clearance. Manufacturer model redistribution terms need individual review.

Redistribution of source artifacts is subject to their respective owners' permission.
