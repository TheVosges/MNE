# MNE — EEG Wavelet Power & Signal Analysis

Bachelor's thesis project (`PRACA DYPLOMOWA - BRYŁKOWSKI ARKADIUSZ.docx`) analyzing EEG recordings (eyes-open vs. eyes-closed conditions and group comparisons) using Python and **MNE-Python**.

## Preview

![Average Wavelet Power](Plots/AVG_Fa10_Fc1.0.png)

![CE vs OE Variation](Plots/Variation_CE_OE_Sep_Fa10_Fc1.0.png)

## Contents

- `ReadDataAndCalcAVRWeveletPower.py` — EEG loading and average wavelet power calculation
- `BoxPlot.py`, `BoxPlotForEveryEye.py`, `BoxPlotForOEAndCe.py` — Statistical boxplots across conditions
- `ShowEyesSeparately.py`, `ShowPlotForAvgMNE.py`, `showVariationMNE.py` — MNE visualizations and variation plots
- `SaveDataForEveryGroup.py`, `saveVariationData.py`, `printVariationData.py`, `controlsIPIN.py` — Group data processing