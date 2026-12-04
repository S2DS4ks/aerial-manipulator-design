# UAV-Mounted Manipulator Design

[简体中文](README_CN.md)

SolidWorks assembly variants, actuator packaging, forward kinematics and engineering review records.

**Technical stack** · SolidWorks, Python, PowerShell

## System architecture

```mermaid
flowchart LR
    A["Joint axes and packaging"]
    B["Versioned CAD assemblies"]
    C["Kinematic and interference checks"]
    D["Version-specific review"]
    A --> B --> C --> D
```

## Versioned assembly validation

The assembly tree defines axis conventions and geometry for forward kinematics and sample-based clearance checks. The Jacobian relation gives the static external-load contribution. A credible actuator load estimate also needs link mass distribution, acceleration and transmission assumptions.

$$
T_{0n}=T_{01}(q_1)\cdots T_{n-1,n}(q_n),\quad \tau_g=J_v(q)^T F_g
$$

## Existing results and validation boundary

V5 Layout R3 Integration 02 recorded zero interference across 45 poses and 39 path samples and an estimated 1.840635 kg. A separate 5R nominal prototype recorded 25 interference pairs. Each result covers its own model and sampling scope.

## How to run

The public edition is a technical study. Executing the original workflow requires the original inputs, software and applicable permissions.

## Evidence and provenance

Sources: versioned SolidWorks design reviews, kinematics and interference reports. Native CAD and manufacturer geometry remain local.
