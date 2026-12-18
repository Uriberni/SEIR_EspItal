# Seasonal influenza in Spain and Italy

**Oriol Calsina · Bachelor's thesis in Biological Systems Engineering · Universitat Politècnica de Catalunya (UPC)**

How well can an SEIR model fitted to the rise of an influenza wave describe what happens after the peak? This MATLAB project compares weekly surveillance data with simulations for nine country–season pairs. Six pairs also include a second model that allows more people to enter the susceptible population.

## Run a first fit

Start with Spain, 2016–17. Open the repository root in MATLAB and run the following in a fresh session. The original scripts clear the workspace and close figures.

```matlab
cd(fullfile('models', 'spain', '2016-2017', 'baseline'))
main_ajust_espgrip1617
```

The script prints the fitted parameters (`x`) and root mean squared error (`Error`), then plots weekly observations against the model's rolling seven-day totals. Inspect `[Inf, Nous_set]` to compare observed and simulated values week by week. Here, `Inf` is the original variable name for the observations.

Use **MATLAB with Optimization Toolbox** for the baseline fits (`fmincon`). The susceptible-inflow scripts use **Global Optimization Toolbox** (`ga`) and **Statistics and Machine Learning Toolbox** (`fitlm`). For parallel evaluation, use **Parallel Computing Toolbox** or set `UseParallel` to `false`. Genetic algorithm results can vary between runs.

## What the model fits

The model updates four compartments daily. Susceptible people (**S**) become exposed (**E**), then infectious (**I**) and finally recovered (**R**). The weekly comparison counts transitions from E to I, so it measures new infections reaching the infectious stage over seven days.

In the Spain 2016–17 example, the [baseline objective](models/spain/2016-2017/baseline/espgrip1617.m) switches between three transmission coefficients as the rolling total crosses thresholds defined relative to the observed peak. The optimizer minimizes weekly RMSE through the peak, inclusive.

The [second fit](models/spain/2016-2017/susceptible-inflow/espgrip1617_S.m) adds people to S from the peak onward and fits the declining part of the curve. This is a modelling assumption. The curves alone cannot identify why susceptibility changed. Both fits use information from the observed season, so the comparison is retrospective.

## Explore the seasons

Open a season, choose `baseline` or `susceptible-inflow`, then run the local `main_ajust_*.m` script. Keep only one variant active at a time. Several folders reuse MATLAB function names, so adding the entire tree to the MATLAB path can load the wrong version.

| Country | Baseline and susceptible inflow | Baseline only | Data only |
| --- | --- | --- | --- |
| Spain | [2016–17](models/spain/2016-2017) · [2017–18](models/spain/2017-2018) · [2023–24](models/spain/2023-2024) | [2018–19](models/spain/2018-2019) | — |
| Italy | [2016–17](models/italy/2016-2017) · [2017–18](models/italy/2017-2018) · [2023–24](models/italy/2023-2024) | [2014–15](models/italy/2014-2015) · [2015–16](models/italy/2015-2016) | [2022–23](models/italy/2022-2023) |

Each fit includes an Excel workbook, an import script, an objective function and plotting code. The original names and comments are mostly in Catalan. Import ranges, starting values and bounds vary by season.

- [Summaries](summaries) contains country-level workbooks and `triple_grafica.m` scripts for comparing seasons.
- [Experiments](experiments) preserves the early Italian inflow trials, an alternative Italy 2017–18 fit and a standalone Spanish plotting draft. The 2014–15 trials still read the baseline workbook as in the original code. The plotting draft requires the Spain 2023–24 importer.
