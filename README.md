# Statistical characterisation of river-flow time series

Eight notebooks that describe daily river flow with STL decomposition, residual analysis and 57 time-series features (35 `tsfeatures` + 22 `catch22`).

**Rivers:** four study rivers (Saugeen in Canada; Gudenå, Storå and Skjern Å in Denmark) and fourteen more rivers: ten Danish (Køge Å, Kolding Å, Havelse Å, Tuse Å, Rohden Å, Brøns Å, Hover Å, Brede Å, Vejle Å, Villestrup Å) and four from the USA of other river types (Flathead: snowmelt; Nehalem: winter rain; Blanco: semi-arid flash floods; Gila: dry, snowmelt and monsoon). Data sources and licences: `data/README.md`.

| Notebook | What it does |
|---|---|
| `1.pipeline` | settings, river list and every function (loading, data checks, STL, features) |
| `2.data-processing` | quality checks, log transform, saves the cleaned log flow |
| `3.stl-decomposition` | STL per river, trend-window check, summary table |
| `4.residual-analysis` | is the STL remainder noise? memory (ACF, AR), monthly spread, GARCH, variance budget |
| `5.features` | 57 features on the whole record and on 5-year slices; variance components per feature |
| `6.pca` | PCA of 47 features on 107 five-year slices; parallel analysis; PCA contribution and river share per feature |
| `7.trend-cycle` | splits the STL trend into a long-term trend (10-year window; 7 years as sensitivity) and a wet/dry cycle; sine-wave test of the window; cycle vs rainfall |
| `8.pca-vs-manual` | links PC1 and PC2 to the manual analysis (residual noise, seasonal share, cycle), river vs period, rainfall |
| `9.stl-settings` | how the STL settings were chosen (the paper's seasonal- and trend-diagnostic plots, on the Saugeen) and a check that they suit all 18 rivers |

Each notebook has a last section that repeats its steps for the fourteen more rivers.

## Running
Python 3.12:

```bash
pip install -r requirements.txt
cd notebooks
for nb in 1.pipeline 2.data-processing 3.stl-decomposition 4.residual-analysis 5.features 6.pca 7.trend-cycle 8.pca-vs-manual 9.stl-settings; do
  jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=3600 $nb.ipynb
done
```

Run them in order: each notebook reads what the previous one saved. Tables and figures are written to `results/` (created on the first run, not stored in the repository). All nine take about 70 minutes on a laptop (measured December 2026): notebook 7 about 45 minutes and notebook 9 about 12 (many slow STL fits), notebook 5 about 6, the others a few minutes each.
