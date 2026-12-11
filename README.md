# Online Store Order Simulation — SENG 363

## Run the model
1. Install AnyLogic Personal Learning Edition (or compatible edition).
2. Open the original `OnlineStoreOrderSimulation.alp` project (add it to this repository).
3. Run `Simulation: Main` for a single configuration; set C to 3, 4 or 5.
4. Run `ServerComparison` for the parameter sweep: C = 3–5, step 1, 20 replications, random seed, 60 minutes.
5. Inspect the console RESULT rows: C, average waiting time (minutes), maximum queue length, utilization (fraction).

## Model inputs
Baseline arrival rate: 20/min; service rate: 6/min per server. Variant B: 40 arrivals/min for 15 minutes, then normal rate. Verify the actual model expressions and flash interval before submission. Exponential inter-arrival and service times are required.

## Files
- Original `.alp` model (team must add)
- `SENG363_Report.pdf`: analysis and recommendation
- `simulation_results.csv`: transcribed console results, rounded to six decimal places
- `comparison.png`: comparison of waiting times

## Team contributions
Each member must commit their own actual work. Record actual meeting dates, attendees and decisions in the report.
