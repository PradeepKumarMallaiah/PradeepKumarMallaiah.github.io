---
title: "Grid-Specific Dynamic Watermarking for Microgrid Security"
excerpt: "Dynamic watermarking for real-time cyberattack detection in DC microgrids."
collection: portfolio
---

## Project Overview

This research investigates Grid-Specific Dynamic Watermarking (GSDW) as a cybersecurity mechanism for detecting malicious manipulation of measurement and communication signals in DC microgrids.

The proposed approach incorporates a known watermarking signal to facilitate the identification of cyber-induced abnormalities while considering the physical characteristics of the power system.

## System Architecture

<img src="{{ '/images/Grid_Dyna/Architecture.png' | relative_url }}" alt="Microgrid System Architecture" width="100%">

*Figure 1.Architecture of proposed OS-based GSDW*

## DC Microgrid Model

<img src="{{ '/images/Grid_Dyna/circuit.png' | relative_url }}" alt="Equivalent DCMG connected to the power system network" width="100%">

*Figure 2.Equivalent DCMG connected to the power system network*

## Design of Grid-Specific Dynamic Watermark signal 

<img src="{{ '/images/Grid_Dyna/circuit.png' | relative_url }}" alt="Equivalent DCMG connected to the power system network" width="100%">

*Figure 3.Design procedure of GSDW signal and its plot in MATLAB plot*

## MATLAB plot of Grid-Specific Dynamic Watermark signal

<img src="{{ '/images/Grid_Dyna/Wm.png' | relative_url }}" alt="MATLAB plot of Grid-Specific Dynamic Watermark signal" width="100%">

*Figure 4.Design procedure of MATLAB GSDW signal*

## Proposed OS-based GSDW detection system with two interconnected DCMGs in the presence of Replay Attack
<img src="{{ '/images/Grid_Dyna/case.png' | relative_url }}" alt="Proposed OS-based GSDW detection system with two interconnected DCMGs" width="100%">

*Figure 5.Proposed OS-based GSDW detection system with two interconnected DCMGs in the presence of Replay Attack*


## Experimental Results

<img src="{{ ''/images/Grid_Dyna/FinalNormal.png' | relative_url }}" alt="Balanced load distribution in MG1 and MG2 during normal operation" width="100%">

*Figure 6. Balanced load distribution in MG1 and MG2 during normal operation without attack and GSDW Signal, with load change point att=4 seconds.*

## Existing system’s inability to detect Replay attack dynamics 

<img src="{{ ''/images/Grid_Dyna/FinalAttack.png' | relative_url }}" alt="Existing system’s inability to detect Replay attack dynamics " width="100%">

*Figure 7. Existing system’s inability to detect Replay attack dynamics at t = 3 seconds, followed by undesired behavior after load change in the absence of GSDW.*

## Real-time detection of Replay Attack

<img src="{{ ''/images/Grid_Dyna/FinalGSDW.png' | relative_url }}" alt="Real-time detection of Replay Attack" width="100%">

*Figure 8. Real-time detection of Replay Attack inducing Non-zero residual (discrepancy) at t=3 seconds using proposed GSDW signal.*

## Observer System behavior for DCMG-1 and DCMG-2 across Various Scenarios

<img src="{{ ''/images/Grid_Dyna/Result.png' | relative_url }}" alt="Observer System behavior for DCMG-1 and DCMG-2 across Various Scenarios" width="100%">

 *Figure 9.Observer System behavior for DCMG-1 and DCMG-2 across Various Scenarios*

 ##  Voltage and current status in various scenarios at Consensus Controller
<img src="{{ ''/images/Grid_Dyna/CCC.png' | relative_url }}" alt=" Voltage and current status in various scenarios at Consensus Controller" width="100%">
 *Figure 9. Voltage and current status in various scenarios at Consensus Controller*

## Research Objectives

- Investigate cyber vulnerabilities in DC microgrid communication and control systems.
- Develop a grid-specific dynamic watermarking mechanism.
- Detect malicious manipulation of measurement signals.
- Evaluate attack detection effectiveness under different operating conditions.

## Technical Approach

- DC microgrid modeling.
- Dynamic watermarking signal design.
- Signal processing-based attack detection.
- Cyber-physical system response analysis.
- Simulation-based performance evaluation.

## Research Tools

MATLAB, Simulink, Signal Processing, Control Systems, and DC Microgrid Modeling.

## Research Dissemination

IEEE Innovative Smart Grid Technologies (ISGT), 2024.

## GitHub Repository

[Grid-Specific Dynamic Watermark Analysis](https://github.com/PradeepKumarMallaiah/Grid-Specific-Dynamic-Watermark-Analysis)
