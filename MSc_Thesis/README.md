# Machine Learning for Fault-Tolerant Energy-Efficient Torque-Vectoring Control of Electric Vehicles with Multiple Powertrains

**MSc Thesis in Automotive Engineering – Politecnico di Torino** (Graduation Session November 2026)

**Candidate:** Tommaso Francesco Massone
**Supervisor:** Prof. Aldo Sorniotti · **Co-supervisors:** Dr. Luca Dimauro, Luca Ciravegna

📄 **[Extended summary (PDF)](Extended_Summary_Massone.pdf)**: the method and the main results in 7 pages. The full thesis is available on request.

---

## Overview

Electric vehicles with one motor per axle can split the driving torque between front and rear to improve both **stability** and **energy efficiency**, and the redundancy of the two powertrains offers the opportunity to **tolerate the failure of one motor**.

This thesis starts from a **nonlinear model predictive controller (NMPC)** that coordinates axle torque vectoring, stability control through the friction brakes and wheel slip control [1], and addresses two of its limitations:

1. **Energy efficiency of its decisions:** four power loss terms were added to the cost function.
2. **Computational cost:** the NMPC was replaced by a **neural network trained by imitation learning with DAgger**.

Finally, both controllers were tested against the **loss of the front motor** during a severe manoeuvre, in the framework of ISO 26262.

## Highlights

| | Result |
|---|---|
| Stability (multiple step steer, μ = 1) | NMPC vs passive vehicle: **−28 %** maximum rear slip angle, **−36 %** yaw rate error slack |
| Energy efficiency | With a free torque split, the motor loss terms move it close to the optimum and cut the powertrain losses by **≈ 4 %** |
| Solver analysis | The original real-time solver **oscillated instead of converging**: found with an offline replica of the OCP and corrected |
| Computational cost | NMPC **114 ms** per call (average) vs network **0.012 ms**: about **9,700 times faster** |
| Imitation accuracy | Median deviation from the NMPC on **22 manoeuvres**: 1.1 % rear slip angle, 0.6 % yaw rate error, final speed within 0.35 km/h |
| Fault tolerance | After a front motor loss both controllers stay stable; only the NMPC reallocates the torque once the fault is detected |

## 1. Simulation and control setup

* **Vehicle:** small dual-motor electric vehicle (IFEVS demonstrator of the EU project Multi-Moby), 657 kg, one motor per axle (72 Nm / 18 kW front, 90 Nm / 21 kW rear) with single-speed gears and open differentials.
* **Plant:** complete dual-motor powertrain modelled in **IPG CarMaker 13.1.3**, migrated from the original CarMaker 4 environment. Simulink writes only the two motor torque targets and the corrective brake torques, as a real control unit would.
* **Controller:** NMPC generated with the **ACADO Toolkit**: 7-DoF double-track prediction model with Magic Formula tyres, horizon N = 2, sampling time 25 ms.
* **Motor losses:** efficiency maps of the two motors obtained by scaling a published polynomial loss model; the same model feeds the cost function and the optimal torque distribution map.

![Controller architecture](figures/fig_controller_architecture.png)

## 2. NMPC with power loss terms

At every sampling instant the NMPC computes the two motor torques, the four corrective brake torques and six slack variables that minimise a weighted least-squares cost over the horizon:

$$
J = \sum_k \Big[ W_1 (T_{m,F} + T_{m,R} - T_{drv})^2 + W_2 (\gamma - \gamma_{ref})^2 + \sum_{ij} W_{3-6}\, \Delta T_{bk,ij}^2 + W_7 s_r^2 + W_8 s_{\alpha_R}^2 + \sum_{ij} W_{9-12}\, s_{\sigma_x,ij}^2 + W_{13} P_{m,F}^2 + W_{14} P_{m,R}^2 + W_{15} P_{Long} + W_{16} P_{Lat} \Big]
$$

The **four new terms** ($W_{13}$–$W_{16}$) are the losses of the front and rear motors and the longitudinal and lateral tyre slip losses. They are computed from quantities already in the prediction model, so no new states, inputs or online data were needed. The tyre terms were made linear in the cost, as the physical losses are, by writing their residual as $\sqrt{P + \varepsilon}$, so that the solver sees exactly the gradient of $W P$.

**A solver artefact.** The first results contradicted the formulation: the longitudinal slip losses grew with their own weight. An offline replica of the optimal control problem showed that the Gauss–Newton iterations of the real-time solver **oscillated between a rear-biased and a front-biased torque split**, so the applied distribution was not the optimum of the cost function. A larger Levenberg–Marquardt regularisation (10 instead of 10⁻⁴) and 1000 iterations per sampling instant fixed it. All the results were obtained with converged solutions.

![Gauss–Newton oscillation](figures/fig_solver_oscillation.png)

**Results on the multiple step steer** (40 % front reference from the recomputed loss map):

| Configuration | max \|α_R\| [deg] | yaw rate error slack RMS [deg/s] | final speed [km/h] | brake losses [kW] | total losses [kW] |
|---|---|---|---|---|---|
| Passive, 40 % front | 4.05 | 5.43 | 63.1 | 0 | 12.12 |
| NMPC | 2.90 | 3.48 | 56.2 | 4.12 | 14.75 |

* On high friction the NMPC keeps the rear slip angle below its 3° bound for the whole manoeuvre, mainly with one short brake intervention at each steering reversal.
* After a sudden friction drop (μ 1 → 0.25) the rear-biased passive vehicle spins out, while the NMPC stays stable.
* The tyre loss terms change the targeted losses only marginally when the split is tracked tightly and the brakes dominate the response.

![Multiple step steer](figures/fig_mss_power_loss_study.png)

**Free torque distribution.** Starting from a non-optimal 60 % front split without a reference to track, the motor loss terms alone move the distribution to 0.46–0.47 and reduce the powertrain losses by about 4 %. This configuration is the expert imitated by the neural network.

![Free distribution](figures/fig_free_distribution.png)

## 3. Imitation learning of the NMPC

With the settings required for convergence, one NMPC call takes on average 114 ms, more than four times the 25 ms sampling period. The NMPC was therefore replaced by a feedforward neural network:

* **Inputs (31):** the 7 vehicle states and 24 online data (reference yaw rate, friction, constraint bounds, steering angles, accelerations, driver torque requests).
* **Network:** two hidden layers of 64 swish neurons, 6,598 parameters.
* **Outputs (6):** two motor torques and four corrective brake torques.

![Network architecture](figures/fig_network_architecture.png)

**Development.** Nine versions were trained, each one motivated by a problem found in the previous one:

| Step | Dataset | What it solved |
|---|---|---|
| Behavioural cloning (v1–v6) | 4 manoeuvres × 10 variants, 31,240 samples | Output margin against false brake activations; L2 regularisation removed (it caused a loss plateau) |
| **DAgger** (v7) | + 20 runs with the network in command, labelled by the NMPC | Removed a 2 Hz closed-loop oscillation in the ramp steer (distribution shift) |
| Mirrored data (v8) | + mirrored copy of the dataset | Symmetric response on left and right turns |
| Normal driving (v9) | + 8 gentle manoeuvres and mirrors, 95,282 samples | No residual torque with the pedal released, no spurious brake interventions |

**DAgger (Dataset Aggregation)** runs the network in closed loop, records the states it actually visits, labels them with the NMPC (which runs in parallel at no extra cost) and retrains on the aggregated dataset. One iteration was enough to remove the oscillation of the network trained by behavioural cloning alone.

![DAgger](figures/fig_dagger_ramp_steer.png)

## 4. Generalisation: manoeuvres never seen in training

The final network was run in closed loop on 22 manoeuvres outside the training data: test runs, mirrored manoeuvres, new parameters inside and outside the training ranges, a **sine with dwell** (FMVSS 126 style, steering rate more than twice the training maximum) and normal driving.

* In every case it improves the passive vehicle by almost the same amount as the NMPC.
* Out-of-range variants are not reproduced worse than in-range ones.
* The largest deviation is on the sine with dwell (+5.8 % maximum rear slip angle), still **−71 %** with respect to the passive vehicle.

![Generalisation summary](figures/fig_generalisation_summary.png)

![Sine with dwell](figures/fig_sine_with_dwell.png)

## 5. Fault tolerance: loss of the front motor

The front motor torque is cut during the first steering reversal of the multiple step steer. The fault is either unknown to the controller or communicated 0.1 s later through the motor torque limit.

| Controller | Fault | max \|α_R\| [deg] | rear motor torque [Nm] |
|---|---|---|---|
| Passive | front motor loss | 5.72 | 13.6 |
| NMPC | undetected / detected | 3.22 / 3.29 | 20.3 / **32.8** |
| Network | undetected / detected | 3.70 / 3.97 | 19.5 / 20.2 |

* Both controllers keep the vehicle stable, even when the fault is undetected.
* Once the fault is detected, **only the NMPC reallocates the torque** to the healthy rear motor. The network ignores the information, because a zero torque limit never appears in its training data.
* The network is therefore **robust but not fault-aware**: a network controller for a real vehicle needs fault scenarios in its training data, or fault handling outside the network (torque reallocation layer, monitor against the parallel NMPC).

![Front motor fault](figures/fig_front_motor_fault.png)

## Conclusions and future work

* Explicit power loss terms make the NMPC energy-aware without new states or inputs, but the **convergence of the real-time solver must be checked explicitly** when strongly nonlinear economic terms are added.
* A small neural network trained with DAgger reproduces the converged NMPC within a few percent at about **one ten-thousandth of its computational cost**, which makes the converged controller compatible with real-time hardware.
* Future work:
  * fault-aware imitation learning, with DAgger repeated in faulty conditions;
  * runtime monitoring of the network;
  * a brake power term in the cost function;
  * a longer prediction horizon for the expert;
  * hardware-in-the-loop and vehicle tests.

## Tools

MATLAB / Simulink · ACADO Toolkit · IPG CarMaker 13.1.3 (CarMaker for Simulink) · MATLAB Deep Learning Toolbox · Simulink Profiler

## References

[1] C. Caponio et al., "Nonlinear model predictive yaw moment control through electric axle and friction brake torque distribution," *IEEE Access*, vol. 13, pp. 106540–106560, 2025.

[2] S. Ross, G. J. Gordon, J. A. Bagnell, "A reduction of imitation learning and structured prediction to no-regret online learning," *AISTATS*, 2011.
