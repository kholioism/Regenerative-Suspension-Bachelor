# Speed-Adaptive Control of Regenerative Suspension for Electric Vehicles

Bachelor thesis by **Khalid Shehabeldin**, B.Sc. Mechatronics Engineering, German University in Cairo (GUC).

The thesis develops a semi-active regenerative suspension in which a **linear electromagnetic motor** replaces the viscous damper. The motor damps body motion and harvests energy into the vehicle's electrical system through a **unidirectional boost–buck converter**. A cascaded controller makes it work:

- **Outer loop:** a **speed-adaptive Model Predictive Controller (MPC)** computes the damper force. Its comfort and road-holding weights are scheduled continuously with vehicle speed through a sigmoid, and force slew-rate constraints keep every reference physically achievable.
- **Inner loop:** a **Sliding Mode Controller (SMC)** tracks the converter current across its boost, buck and passive operating regions.

![Cascaded control architecture](Poster/Topology2.png)

## Results

The controller was compared with a passive damper and a Hybrid Skyhook–Groundhook (HSG) baseline, on deterministic resonance inputs and on stochastic ISO road profiles (Class B and D).

| Scenario | Metric | MPC vs passive | HSG vs passive |
|---|---|---|---|
| 1.3 Hz sprung-mass resonance | Body acceleration RMS | **−15.2 %** | +2.5 % (worse) |
| 10.9 Hz unsprung-mass resonance | Tyre dynamic load RMS | **−36.7 %** | +27.7 % (worse) |
| ISO Class B and D roads, high speed | Tyre dynamic load | **−7.2 % to −8.0 %** | – |
| Force tracking at 1.3 Hz | Body-acceleration tracking error | **0.0 %** | 82.0 % |

The HSG law commands forces the actuator physically cannot deliver, so its real performance collapses. The MPC's predictive horizon and slew-rate limits produce smooth, feasible references that the electrical actuator follows exactly, and the system harvests a steady baseline of power while doing so.

## Repository structure

```
.
├── Khalid Shehabeldin Bachelor Thesis/   # LaTeX source and compiled thesis (bachelor.pdf)
├── Models/
│   ├── QuarterCarModel/                  # mechanical quarter-car model
│   ├── PassiveQuarterCar.slx, SkyHookController.slx, GroundHookController.slx,
│   │   HybridSkyGroundHookController.slx, MPCController.slx   # controller studies
│   ├── RegenModel.slx, vibration_harvester.slx                # electromagnetic damper and harvesting
│   └── CascadedSystem/
│       ├── SkyGroundSMC.slx              # SMC current loop
│       └── Resulting Models/
│           ├── PassiveModel.slx, HSGModel.slx, MPCModel.slx   # final comparison models
│           └── Results/                  # KPI scripts, KPI tables and graphs
├── Results/                              # comfort, performance and economy plots (MPC and HSG)
├── Poster/                               # architecture and converter figures
├── Presentation/
└── Literature Review/
```

## Running the models

Requirements: MATLAB and Simulink with the **Model Predictive Control Toolbox**.

1. Load the controller parameters from `Models/CascadedSystem/` (`MPCVariables.mat`, `SkyGroundSMCVariables.mat`).
2. Run `PassiveModel.slx`, `HSGModel.slx` or `MPCModel.slx` in `Models/CascadedSystem/Resulting Models/`.
3. In `Results/`, `generate_road_scenarios.m` creates the ISO road profiles. `analyzeWorkspaceSimulations.m` and `extractSuspensionKPIs.m` compute the KPIs and write `Thesis_KPI_Table.xlsx`.

## Thesis

The full thesis is [`Khalid Shehabeldin Bachelor Thesis/bachelor.pdf`](Khalid%20Shehabeldin%20Bachelor%20Thesis/bachelor.pdf).

**Keywords:** semi-active suspension, energy regeneration, model predictive control, sliding mode control, buck–boost converter, adaptive weight scheduling, vehicle dynamics.

---

[LinkedIn](https://www.linkedin.com/in/khalidshehabeldin)
