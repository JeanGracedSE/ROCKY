# ROCKY

**R**andom forest **O**bject-of-interest **C**lassifier for the **K**epler surve**Y**

ROCKY classifies Kepler Objects of Interest (KOIs) as confirmed planets or false positives. It was written for a BSc dissertation at the University of Manchester on the limits of exoplanet detection for Earth-like planets.

## Data

Download the cumulative KOI table as a CSV from the [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/) and save it as `koi_cumulative.csv` next to the notebook. The results below use the table from 9 October 2026. Later versions may give different numbers.

Columns needed: `kepid`, `kepoi_name`, `koi_disposition`, `koi_pdisposition`, `koi_score`, `koi_period`, `koi_impact`, `koi_duration`, `koi_prad`, `koi_model_snr`, `koi_steff`, `koi_slogg`, `koi_insol`.

## Run

```
pip install "scikit-learn>=1.4" numpy pandas matplotlib scipy notebook
jupyter notebook 2026-12-13_koi_RF_ROCKY.ipynb
```

Run all cells in order. This takes a few minutes. Settings are in section 1. Set `EVALUATE_ON` to `"validation"` while tuning and `"test"` for the final scores.

## Method

- **Labels:** 2,748 confirmed planets and 4,839 false positives (`koi_disposition`). The 1,977 candidates are left out of training and classified afterwards.
- **Features:** period, impact parameter, duration, planet radius, S/N, star temperature, surface gravity and number of sibling KOIs.
- **Split:** 70/15/15 by host star, stratified by class and by whether the KOI is Earth-like (0.5-2 Earth radii, 0.25-2 times Earth's insolation).
- **Model:** scikit-learn random forest with 80 trees, maximum depth 5 and balanced class weights.

## Results

Test set: 1,172 KOIs, 418 of them confirmed planets.

| Metric | Score |
|---|---|
| Accuracy | 0.898 ± 0.009 |
| AUROC | 0.964 ± 0.007 |
| Precision (planets) | 0.808 ± 0.018 |
| Recall (planets) | 0.935 ± 0.012 |
| F1 (planets) | 0.867 ± 0.012 |
| AUROC, Earth-like (26 KOIs, 7 confirmed) | 0.936 ± 0.051 |

ROCKY calls 738 of the 1,977 candidates planets.

## Output

- `2026-12-14_ROCKY_split.csv`: the data chunk each KOI was assigned to
- `<date>_ROCKY_candidate_labels.csv`: ROCKY's probability and label for each candidate

Figures are shown in the notebook and not saved.

## Limitations

Confirmed planets are not a random sample of planets. Most confirmed Earth-like planets orbit cool stars on short periods, so the Earth-like score does not show that ROCKY can find Earth-like planets around Sun-like stars. Its probabilities rank candidates and are not the chance that a candidate is a planet.

## Author

J.G. de Souza Etchells
