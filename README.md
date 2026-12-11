
# Online Store Order Simulation — SENG 363

## Student Information
- Name: Mohammed Hussain Albaqawi
- Student ID: 202201961
- Course: SENG 363
- Project Variant: B — Flash Sale

## Project Overview
This project uses Discrete-Event Simulation (DES) in AnyLogic to analyze an online store order processing system. The objective is to determine an appropriate number of servers while maintaining an average waiting time below 30 seconds and avoiding excessive server idle time.

## Run the Model
1. Install AnyLogic Personal Learning Edition (or a compatible edition).
2. Open `OnlineStoreOrderSimulation2.alp`.
3. Run `Simulation: Main` for a single configuration.
4. Set the server capacity (C) to 3, 4, or 5.
5. Run `ServerComparison` to compare server configurations.
6. Review the simulation results and queue performance.

## Simulation Configuration
- Baseline arrival rate: 20 orders/minute.
- Service rate: 6 orders/minute per server.
- Flash sale arrival rate: 40 orders/minute for 15 minutes.
- Server configurations: 3, 4, and 5.
- Simulation duration: 60 minutes.
- Replications: 20 per configuration.
- Random seed: Random.
- Required distributions: Exponential inter-arrival and service times.

## Performance Metrics
- Average waiting time.
- Maximum queue length.
- Server utilization.

## Baseline Results

| Servers | Average Waiting Time (sec) | Utilization |
|---------|----------------------------|-------------|
| 3       | 177.53                     | 98.83%      |
| 4       | 10.51                      | 83.97%      |
| 5       | 2.09                       | 67.32%      |

## Flash Sale Results

| Servers | Average Waiting Time (sec) | Utilization |
|---------|----------------------------|-------------|
| 3       | 511.69                     | 99.10%      |
| 4       | 274.23                     | 94.02%      |
| 5       | 111.75                     | 84.83%      |

## Recommendations
- Four servers are recommended under normal operating conditions.
- Five servers provide the best performance among the tested flash sale configurations.
- None of the tested configurations achieved the 30-second waiting time target during the flash sale.
- Additional temporary server capacity should be evaluated during peak demand.

## Repository Files
- `OnlineStoreOrderSimulation2.alp` — Original AnyLogic simulation model.
- `README.md` — Project documentation and execution instructions.
- `simulation_results.csv` — Experimental simulation results.
- `comparison.png` — Performance comparison chart.

## Project Report
The final project report is submitted separately through Blackboard.

## Project Contributions
This project was completed individually by Mohammed Hussain Albaqawi, including model development, simulation experiments, data analysis, documentation, and repository management.

## Tools Used
- AnyLogic
- GitHub

## Repository
https://github.com/el3tb/SENG363-OnlineStoreOrderSimulation
