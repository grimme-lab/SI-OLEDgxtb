# RiBS – Structures and reference data

This folder contains all structures of the RiBS set provided in the repository
https://github.com/the-matter-lab/Rational-design-of-organic-molecules-with-inverted-gaps
for which ADC(2)/aug-cc-pVDZ data was available (we call this subset the RiBS69k set).

When using these structures or the reference data, please cite the original work:

- https://doi.org/10.1016/j.matt.2024.01.002

## Contents

- `RiBS69k_QE-g-xTB_family_XX.tar.gz` – computed results of families 2–16, one archive per family
- `RiBS69k_data.csv` – ADC(2)/aug-cc-pVDZ (reference) and CC2/aug-cc-pvDZ ST gaps (taken from the repository and
  publication above) together with the ST gaps computed with QE-g-xTB@(Mixed)

## Unpacking

To unpack all archives at once:

    for f in RiBS69k_QE-g-xTB_family_*.tar.gz; do tar -xzf "$f"; done
