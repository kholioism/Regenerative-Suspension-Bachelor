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
└── Presentation/
```

## Key literature

These are the main sources behind the thesis. The papers are linked rather than stored here because most of them are under publisher copyright. The full bibliography is in `Khalid Shehabeldin Bachelor Thesis/bachelor.bib`.

**Regenerative suspension: reviews**
- Zhang J., Peng Z., Zhang L., Zhang Y. — [A Review on Energy-Regenerative Suspension Systems for Vehicles](https://www.iaeng.org/publication/WCE2013/WCE2013_pp1889-1892.pdf), WCE 2013
- Lv X. et al. — [Research Review of a Vehicle Energy-Regenerative Suspension System](https://doi.org/10.3390/en13020441), *Energies*, 2020
- [A Review of Electromagnetic Energy Regenerative Suspension System & Key Technologies](https://doi.org/10.32604/cmes.2022.023092), *CMES*, 2022
- Demir V. G., Savran E. — [The Role of Regenerative Suspension in Energy-Efficient and Comfortable Electric Vehicle Driving](https://doi.org/10.64808/engineeringperspective.1886607), *Engineering Perspective*, 2026

**Regenerative suspension: design and control**
- Hsieh C.-Y. — [Energy Harvesting and Control of a Regenerative Suspension System using Switched Mode Converters](https://summit.sfu.ca/item/14897), PhD thesis, Simon Fraser University, 2014
- Huang B. — [An Energy-Regenerative Vehicle Suspension System: Development, Optimization, and Improvement](https://summit.sfu.ca/item/16653), PhD thesis, Simon Fraser University, 2016
- Algethami A. — [Regenerative Suspension System Modeling and Control](https://hdl.handle.net/1969.1/173094), PhD dissertation, Texas A&M University, 2017
- Shi D. et al. — [Design and experiment study of a semi-active energy-regenerative suspension system](https://doi.org/10.1088/0964-1726/24/1/015001), *Smart Materials and Structures*, 2015
- Casavola A. et al. — [A multiobjective H∞ control strategy for energy harvesting in regenerative vehicle suspension systems](https://doi.org/10.1080/00207179.2017.1293298), *International Journal of Control*, 2018
- [Research on Energy-Regenerative Performance of Suspension System with Semi-Active Control](https://doi.org/10.1007/s42417-019-00144-x), *Journal of Vibration Engineering & Technologies*, 2019
- [Research on damping and energy recovery characteristics of a novel mechanical-electrical-hydraulic regenerative suspension system](https://ssrn.com/abstract=4162398), SSRN preprint
- Alrefaie A. et al. — [Semi-Active Road-Vehicle Dynamics by implementing Neuro-Fuzzy Controlled damper](https://ieeexplore.ieee.org/search/searchresult.jsp?queryText=Semi-Active%20Road-Vehicle%20Dynamics%20by%20implementing%20Neuro-Fuzzy%20Controlled%20damper), CCE 2022

**Electromagnetic damper, ball screw and motor modelling**
- Kawamoto Y., Suda Y., Inoue H., Kondo T. — [Modeling of Electromagnetic Damper for Automobile Suspension](https://doi.org/10.1299/jsdd.1.524), *Journal of System Design and Dynamics*, 2007
- Bao W. — [Main Parameters Analysis of Ball Screw Shock Absorber on Suspension System Performance](https://doi.org/10.4271/2015-01-1504), SAE Technical Paper 2015-01-1504
- Varanasi K. K., Nayfeh S. A. — [The Dynamics of Lead-Screw Drives: Low-Order Modeling and Experiments](https://doi.org/10.1115/1.1771690), *Journal of Dynamic Systems, Measurement, and Control*, 2004
- [A survey of modeling and control in ball screw feed-drive system](https://doi.org/10.1007/s00170-022-09506-4), *International Journal of Advanced Manufacturing Technology*, 2022
- Fazdi M. F., Hsueh P.-W. — [Parameters Identification of a Permanent Magnet DC Motor: A Review](https://doi.org/10.3390/electronics12122559), *Electronics*, 2023

**Vehicle model, power electronics and MPC**
- Maher D., Young P. — [An insight into linear quarter car model accuracy](https://doi.org/10.1080/00423111003631946), *Vehicle System Dynamics*, 2011
- [Data-Driven Modeling of DC–DC Power Converters](https://doi.org/10.3390/electronics13193890), *Electronics*, 2024
- Clark W. R. — [Control of a Beam-Hoverboard Self-Transportation System with Model Predictive Control](https://scholar.google.com/scholar?q=%22Control+of+a+Beam-Hoverboard+Self-Transportation+System+with+Model+Predictive+Control%22), MS thesis, Northeastern University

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
