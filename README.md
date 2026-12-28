# MSc-Automotive-Engineering-Portfolio
Collection of MSc Automotive Engineering projects. Focus on Vehicle Dynamics Control (NMPC, Imitation Learning), EM4HEV, ADAS, CFD and FEM Structural Analysis.

# Automotive Engineering Portfolio

Welcome to my academic portfolio! This repository collects the key technical projects I developed during my MSc in Automotive Engineering at Politecnico di Torino, including my Master's thesis.

Here you will find detailed reports and presentations covering the following areas of vehicle engineering: **Vehicle Dynamics Control, Energy Management, ADAS, Aerodynamics, Connected Vehicles (EV Charging) and Structural Analysis**.

## Repository Contents

| # | Project | Area | Main tools |
|---|---|---|---|
| 1 | [MSc Thesis: Machine Learning for Fault-Tolerant Energy-Efficient Torque-Vectoring Control of Electric Vehicles with Multiple Powertrains](#1-msc-thesis--machine-learning-for-fault-tolerant-energy-efficient-torque-vectoring-control) | Vehicle Dynamics Control, Machine Learning | MATLAB/Simulink, ACADO Toolkit, IPG CarMaker |
| 2 | [HEV Energy Management Systems (EM4HEV)](#2-hev-energy-management-systems-em4hev) | Energy Management | MATLAB, Dynamic Programming |
| 3 | [Vehicle Control & ADAS](#3-vehicle-control--adas) | Control Systems | MATLAB/Simulink |
| 4 | [Aerodynamics & CFD Analysis](#4-aerodynamics--cfd-analysis) | Aerodynamics | STAR-CCM+ |
| 5 | [Dynamic EV Charging Routing & Reservation](#5-dynamic-ev-charging-routing--reservation) | Connected Vehicles | FESTA / FOT, 4G LTE / 5G |
| 6 | [Numerical Modelling & FEM](#6-numerical-modelling--fem) | Structural Analysis | FEM pre- and post-processors |

---


### 1. MSc Thesis â€“ Machine Learning for Fault-Tolerant Energy-Efficient Torque-Vectoring Control of Electric Vehicles with Multiple Powertrains

**Supervisor:** Prof. Aldo Sorniotti â€“ Politecnico di Torino, DIMEAS, Vehicle Dynamics Group

**Tools used:** MATLAB/Simulink, ACADO Toolkit (NMPC code generation), IPG CarMaker 13.1.3 (co-simulation), neural network training and DAgger

Case study: a small dual-motor electric vehicle (one motor per axle, 657 kg), modelled in CarMaker and controlled from Simulink through the motor torque targets and the friction brake torques, as a real control unit would.

* **Energy-efficient NMPC:** extension of a Nonlinear Model Predictive Controller that coordinates axle torque vectoring, friction brakes and wheel slip control (7-DoF double-track prediction model, Magic Formula tyres, 25 ms sampling time). Four power-loss terms were added to the cost function: front and rear motor losses, longitudinal and lateral tyre slip losses.
  * On a multiple step steer the NMPC reduces the maximum rear slip angle by 28 % and the yaw rate error by 36 % compared with the passive vehicle, and stays stable after a sudden friction drop where the passive vehicle spins out.
  * With a free front/rear torque distribution, the motor loss terms bring the split close to the efficiency optimum and reduce the powertrain losses by about 4 %.
* **Imitation learning with DAgger:** the NMPC (about 114 ms per call on average) was replaced by a neural network (31 inputs, two hidden layers of 64 neurons, 6 control actions) trained on the NMPC's decisions. DAgger (Dataset Aggregation) was used to correct the distribution shift between training and closed-loop driving.
  * The network runs about 9,700 times faster (0.012 ms per call) and reproduces the NMPC within a few percent on 22 manoeuvres outside the training data, including out-of-range parameters and a sine with dwell never seen in training.
* **Fault tolerance:** loss of the front motor during the manoeuvre, analysed with reference to ISO 26262. Both controllers keep the vehicle stable, but only the NMPC reallocates the torque once the fault is detected: a network controller for a real vehicle needs fault scenarios in its training data.

**Contents:** thesis report and defence presentation.

---

### 2. HEV Energy Management Systems (EM4HEV)

**Tools used:** MATLAB, Dynamic Programming, Quasi-static Modelling

Development of control strategies for a Series Hybrid Electric Vehicle (HEV) to minimize fuel consumption and battery aging.

* **Rule-Based Control:** Implementation of a deterministic strategy on a quasi-static HEV model tested on WLTP cycles.
* **ECMS (Equivalent Consumption Minimization Strategy):** Real-time optimization algorithm balancing fuel and electrical energy usage (tested on Artemis cycles).
* **Adaptive-ECMS (A-ECMS):** Advanced strategy with SOC feedback control to adapt the equivalence factor to real-world driving conditions (WLTP, Turin Test Cycle).
* **Dynamic Programming (DP):** Global optimization algorithm used to find the theoretical benchmark for fuel economy and battery lifetime extension.

---

### 3. Vehicle Control & ADAS

**Tools used:** MATLAB/Simulink

* **ACC & LKA Design:** Development of Adaptive Cruise Control and Lane Keeping Assist systems.
* **Controller Comparison:** Performance analysis of PID vs. Stanley controllers in different driving scenarios to optimize safety and responsiveness.

---

### 4. Aerodynamics & CFD Analysis

**Tools used:** STAR-CCM+, CFD simulation

* **Alfa Romeo Mito CFD Analysis:** A comprehensive study of the vehicle's aerodynamic performance, focusing on Drag (Cd) and Lift (Cl) coefficients.
* **Rim & Tyre Influence:** Investigation into how rotating wheels and tyre deformation affect the overall vehicle aerodynamics compared to stationary conditions.

---

### 5. Dynamic EV Charging Routing & Reservation

**Tools used:** FESTA Framework, FOT methodology, 4G LTE / 5G network analysis

* Design of a V2N service for proactive EV charger discovery and reservation across urban and motorway scenarios.
* The architecture follows a TCU â†’ MSP Cloud â†’ CPO pipeline with uplink telemetry every 10â€“30 s and downlink latency < 100 ms.
* Three Technical Research Questions (TRQs) are defined and mapped to measurable KPIs: Age of Information (30â€“60 s), Coverage Probability (99 %) and Service Reliability (99 %, < 5 s).
* Communication technology selection justifies 4G LTE as the current standard (99 % highway coverage, 30â€“50 ms latency), with 5G SA (Stand Alone) as the future-proof evolution.
* Validation follows the FESTA framework with Naturalistic Field Trials and statistical KPI analysis.

---

### 6. Numerical Modelling & FEM

**Tools used:** FEM solvers, Mesh optimization

* **Structural Component Analysis:** Finite Element Method (FEM) analysis of critical components, including:
  * **Engine Rod:** Stress distribution and mesh convergence studies.
  * **Vehicle Frame:** Torsional and bending stiffness evaluation.
  * **T-Joints & Cantilever Beams:** Analysis of welding spacing and structural integrity.


---
### Contact
Feel free to browse the files to see the methodology and results of my work.
Connect with me on [LinkedIn Profile](https://www.linkedin.com/in/tommaso-massone-237baa1ab/) | massonetommaso0@gmail.com
