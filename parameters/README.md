# BRIDGE experiment parameters

Parameter files for *Bridging Annual Carbon Caps and Daily Unit Commitment via Differentiable Surrogate-Based Budget Reallocation*. The case studies cover the modified Garver six-bus system and the 2022 HRP38 system.

| File | Contents |
| --- | --- |
| [systems_and_surrogates.json](systems_and_surrogates.json) | System definitions, sampling grids and calendar splits, surrogate architectures, and training and evaluation settings |
| [systems/garver6_network.json](systems/garver6_network.json) | Static network and unit parameters for the modified Garver case |
| [systems/hrp38_network.json](systems/hrp38_network.json) | Static network and unit parameters for HRP38 |
| [systems/surrogate_normalization.json](systems/surrogate_normalization.json) | Normalization coefficients tied to the evaluated surrogate checkpoints |
| [case_study_protocols.json](case_study_protocols.json) | Garver joint MILP and typical-day protocols, HRP38 static schedules and daily UC, and the 2022 rolling and frequency protocols |
| [protocols/solver_options.json](protocols/solver_options.json) | IPOPT/MUMPS options and Gurobi versions and limits where the solver records identify them |

The HRP38 static and rolling planning cases share an upper reservoir bound of 69,195,171.6 MWh, an initial inventory and terminal target of 34,597,585.8 MWh, a zero direct spillage price, and a 16,000 CNY/MWh terminal-water shortfall charge. The frequency sweep uses annual caps of 550, 600, and 650 Mt and schedules 1, 12, 52, and 365 replans. JSON keys or adjacent unit definitions give the units of machine-readable values.

Source identifiers and SHA-256 fingerprints connect the settings to the archived experiment records. This release provides parameter files and provenance. The underlying operating time series, generated UC labels, checkpoints, solver logs, and implementation are separate research artifacts. The retained planning receipts for the 550 and 650 Mt TD48 baselines record the time limit and target MIP gap. The solver-version fields remain null where a native version record is unavailable.

