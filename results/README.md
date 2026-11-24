# Raw data and statistical evaluation

This folder contains the raw data and the statistical evaluation for all
benchmark sets studied in this work.

## Benchmark sets

| Set       | Reference                                   |
|-----------|---------------------------------------------|
| NAH159    | https://doi.org/10.1021/acs.jpclett.4c01649 |
| INVEST15  | https://doi.org/10.1021/acs.jpclett.4c01649 |
| MR-TADF   | https://doi.org/10.1021/acs.jpclett.4c03192 |
| RiBS680   | https://doi.org/10.1016/j.matt.2024.01.002  |
| STGABS27  | https://doi.org/10.1021/acs.jpca.4c03273    |

When using the reference data of a set, please cite the corresponding original work.

## Contents

- `raw_data.xlsx` – computed values and reference data for all systems
  (one sheet per set)
- `statistical_results.xlsx` – error statistics of the computed values with
  respect to the reference data (one sheet per set)
- `NAH159_g-xTB_structures/` – NAH159 structures re-optimized with g-xTB,
  together with the original structures (see the README in that folder)
- `RiBS69k_QE-g-xTB/` – RiBS69k structures, reference ADC(2) and CC2 data, and the
  computed QE-g-xTB@(Mixed) gaps (see the README in that folder)
