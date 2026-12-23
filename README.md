# Supermarket simulation

[Supermarket_Simulation.ipynb](notebooks/Supermarket_Simulation.ipynb) implements the discrete-event simulator, the Section 1.3 M/M/1 validation, and the Section 1.2 supermarket experiments.

## Execute the notebook

From the project root in PowerShell, use the existing Python 3.14.5 virtual environment. If the `cs-project` kernel is missing, register it inside that environment.

```powershell
.\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name cs-project --display-name "Python 3.14.5 (cs-project)"
```

Execute all cells and save their outputs in the notebook. The full matrix and sensitivity analysis can take several minutes.

```powershell
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=cs-project --ExecutePreprocessor.timeout=3600 --ExecutePreprocessor.record_timing=False notebooks/Supermarket_Simulation.ipynb
```

For interactive use, launch `.\.venv\Scripts\python.exe -m jupyterlab`, open the notebook, select `Python 3.14.5 (cs-project)`, and run all cells.

## Run a replication

```python
result = simulate(
    n=8, arrival_rate=5.6, service_rate=1.0, warm_up=10.0,
    measurement_duration=50.0, seed=42, d=2,
)
```

`arrival_rate` is the total system rate and `service_rate` applies to each server. To compare `d=1` and `d=2` with matching arrivals and service durations, keep both rates and the replication seed fixed. Use `n=1, d=1` for M/M/1 runs.

The result contains the configuration, stop time, measured arrival and completion counts, and mean waiting, sojourn, and service times. Only jobs arriving in `[warm_up, warm_up + measurement_duration)` contribute to the counts and means. The simulation continues processing arrivals during follow-up until those jobs finish. An empty cohort returns `None` for the means. Set `debug=True` for a per-job trace on short runs.

## M/M/1 validation

Run the full notebook with the command above to rerun the deterministic checks and regenerate the validation tables and figure. The validation uses one server with service rate 10 and arrival rates 8 and 9.5. Each rate uses seeds 101, 202, 303, 404, and 505, with 1,000 units of warm-up followed by a 10,000-unit measurement window. The initialization comparison pairs 100-unit windows starting at times 0 and 1,000 by seed.

- [Steady-state replications](results/raw/mm1_validation.csv) and [summary](results/processed/mm1_validation_summary.csv), including theoretical values, sample standard deviations, relative errors, and 95% Student-t intervals based on five replication estimates per rate.
- [Short-window replications](results/raw/mm1_transient.csv) and [initialization summary](results/processed/mm1_transient_summary.csv), including the paired warm-up differences.
- [Waiting and sojourn comparison figure](figures/mm1_validation.png) with 95% confidence intervals.

## Supermarket experiments

The full notebook runs 80 main replications for 8 and 100 servers, four normalized loads, two routing policies, and five replications per configuration. Warm-up lasts 4,000 simulated time units, followed by a 20,000-unit measurement window. Both policies share the seed `100000 * n + int(round(100 * load)) * 100 + replication_index` for each matched pair, where the replication index runs from 1 through 5.

The sensitivity analysis reuses the ten main replications for 8 servers at load 0.95. It adds 20 runs across two alternatives with the same seeds. One moves the measurement start to 8,000 and the other doubles the measurement duration to 40,000. All intervals are Student-t intervals based on five replication estimates or five paired differences.

- Main data and statistics are in the [replication results](results/raw/supermarket_results.csv), [configuration summary](results/processed/supermarket_summary.csv), and [paired policy differences](results/processed/supermarket_paired_differences.csv).
- Sensitivity data and statistics are in the [replication results](results/raw/supermarket_sensitivity.csv), [window summary](results/processed/supermarket_sensitivity_summary.csv), [paired policy differences](results/processed/supermarket_sensitivity_paired_differences.csv), and [paired window differences](results/processed/supermarket_sensitivity_window_differences.csv).
- Figures show the [raw sojourn comparison](figures/supermarket_raw_sojourn.png), the [paper Figure 2 trend comparison](figures/supermarket_paper_figure2.png), and [sensitivity to the measurement window](figures/supermarket_sensitivity.png).
