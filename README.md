# Exoskeleton simulation and controller evaluation

When should an exoskeleton change how much assistance it provides? I studied how to infer movement intent and update assistance, then built a MuJoCo testbed to measure joint motion and cuff forces during walking.

[![Assisted walking with joint and interface diagnostics](media/coupled.gif)](https://gem-dot.github.io/walk.html)

[Watch both runs](https://gem-dot.github.io/walk.html) · [Controller](#control-algorithm) · [Platform](#simulation-platform) · [Evaluation](#simulation-results)

## From intent to assistance

I first used simulated muscle activation to adjust joint stiffness and an event trigger to decide when to sample the state for the control policy ([YAC](https://github.com/gem-dot/YAC-2026-Event-Triggered-ADP)). The next challenge was estimating intent when signals arrive at different times. I used Bayesian fusion to match delayed foot pressure to earlier muscle activity ([ROBIO](https://github.com/gem-dot/ROBIO-2026-Bayesian-Fusion)). I then studied how to balance motion tracking and interaction forces, using a differential game to coordinate admittance and impedance and a trigger to refresh the learned correction ([ISCOA](https://github.com/gem-dot/ISCOA-2026-Differential-Games)).

To test the original event trigger over a full stride, I ported the YAC controller from MATLAB to a bilateral hip and knee exoskeleton in MuJoCo. I coupled it to a 22-muscle MyoAssist model and compared two six-second walks from the same initial state, one with zero commanded torque and one with assistance.

## Control algorithm

A simulated muscle activation signal schedules impedance. Each control cycle reads joint motion and interaction forces, computes nominal assistance and adds a learned correction. The four outputs apply torque at the left and right hips and knees.

The bilateral adaptation uses **one event decision for both legs**. On an event, the policy takes a new state sample. Between events it retains the last sample while the critic continues to update at the control rate. This separates the timing of state sampling from learning.

![Signal flow from the coupled model through feedback, control and actuation](media/walk-system.svg)

## Simulation platform

| Component | Configuration |
| --- | --- |
| Human model | [NeuMove Lab’s MyoAssist](https://github.com/neumovelab/myoassist/tree/c10883728bbe20894d1ab59b848d3f4ba57c2a29), 22 simulated muscles |
| Device | 8 kg bilateral exoskeleton with four hip and knee torque commands |
| Interfaces | Waist, two thighs and two shanks |
| Timing | MuJoCo 3.3.3 at 1 kHz, one controller cycle per ten physics steps |
| Matched conditions | Vasti strength at 60% of baseline in both coupled runs |

[Human model at baseline strength](media/human.mp4) · [Assisted walk](media/walk.mp4) · [Zero torque and assistance side by side](media/compare.mp4)

## Simulation results

Both simulations reached six seconds. The right thigh cuff carried a similar RMS load in both runs. The curves show when the loads diverged within a step.

![Right knee tracking and the right thigh cuff load over six seconds](media/gait.svg)

| Right thigh cuff force | Zero torque | Bilateral assistance |
| --- | ---: | ---: |
| Mean magnitude | 11.42 N | 11.53 N |
| RMS magnitude | 13.53 N | 13.53 N |
| Peak magnitude | 45.04 N | 45.17 N |

The assisted controller sampled a new policy state on **426 of 507 valid cycles**. Across these cycles, tracking RMSE was 10.12° at the left hip, 8.54° at the right hip, 10.30° at the left knee and 10.27° at the right knee.

### How to read the measurements

- [Interface forces](evaluation/interface.csv) use all 601 logged instants from 0 to 6 seconds, including initialization. RMS is the square root of the mean squared force magnitude.
- [Joint tracking](evaluation/tracking.csv) uses the 507 cycles with valid reference and controller flags from 0.93 through 5.99 seconds. Each error is the simulated joint angle minus its reference, converted to degrees before aggregation.
- The [YAC study](https://gem-dot.github.io/yac.html) measured cumulative squared interaction torque in a separate model. These paired runs measure simulated cuff loading, joint motion and event timing.

[First-author papers](https://github.com/gem-dot#academic-research) · [Contact Huanbo Xu](mailto:huanboxu2026@163.com)
