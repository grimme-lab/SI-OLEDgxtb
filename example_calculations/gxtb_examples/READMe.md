# Excited-state calculations with `gxtb`

This repository contains example calculations with the `xtb_ST-gxtb` binary for two approaches to the lowest singlet and triplet excited states (S1, T1) and the singlet–triplet gap:

- **ΔSCF**: S1 and T1 are converged as separate SCF solutions with the maximum overlap method (MOM), starting from the ground-state orbitals.
- **QE (quasiparticle energies)**: the anion (N+1) and cation (N−1) doublets are computed as ordinary ground-state SCF calculations. Their frontier orbital energies are then used in post-processing.

All calculations need a g-xTB parameter file, which is passed to the binary with `--gxtb`. Charge, spin and orbital occupations are read from small control files in the working directory:

| File    | Content                                                       |
|---------|---------------------------------------------------------------|
| `.CHRG` | molecular charge (omitted for neutral molecules)              |
| `.UHF`  | number of unpaired electrons (N<sub>α</sub> − N<sub>β</sub>)  |
| `.OCC`  | target orbital occupations for a MOM excited-state calculation |

In the examples below, `$gxtbPARAM` is the path to the parameter file and `struc.xyz` is the structure. The number of threads is set by `OMP_NUM_THREADS`, and `OMP_STACKSIZE` sets the stack size per thread (increase it if larger molecules crash):

```bash
export gxtbPARAM=/path/to/param/gxtb-030926-release.toml
export OMP_NUM_THREADS=2
export OMP_STACKSIZE=2G
```

### Creating AX and FX parameter files

A variant parameter file is a copy of `gxtb-030926-release.toml` in which only the `[exchange]` section is changed. In the original file this section reads:

```toml
[exchange]
frscale = 0.1500000000000000
omega = 0.2000000000000000
lrscale = 0.8500000000000000
```

**AX (amount of exchange):** change `frscale` and `lrscale`. The two values must add up to 1.0. The AX number is `frscale` × 1000, so AX120 means `frscale = 0.12`:

```toml
[exchange]
frscale = 0.1200000000000000
omega = 0.2000000000000000
lrscale = 0.8800000000000000
```

**FX (range separation):** change only `omega`. The FX number is `omega` × 1000, so FX250 means `omega = 0.25`:

```toml
[exchange]
frscale = 0.1500000000000000
omega = 0.2500000000000000
lrscale = 0.8500000000000000
```

Technically, both changes can be combined, but we advise against doing so.

---

## 1. ΔSCF calculations

A ΔSCF calculation always consists of a ground-state run followed by one or more excited-state runs. Each run uses its own directory, and every excited state starts from the converged ground-state orbitals.

### 1.1 Ground state (S0)

For the singlet ground state, an unrestricted calculation needs to be performed, which is done with the `--spinpol` keyword (and `.UHF` = 0):

```bash
mkdir S0 && cd S0
cp ../struc.xyz .
echo 0 > .UHF

xtb_ST-gxtb struc.xyz --gxtb $gxtbPARAM --spinpol > xtb.out
```

The file `xtbrestart` contains the converged ground-state orbitals. The excited-state calculations need this file for the initial orbital guess.

### 1.2 Excited state (S1 or T1)

For each excited state, create a new directory and copy in the structure and the ground-state `xtbrestart`. `xtb_ST-gxtb` reads `xtbrestart` automatically when it is present. Note that the excited-state run overwrites `xtbrestart` with its own orbitals!

The target occupation is defined in `.OCC`. The first line holds the α occupations and the second line the β occupations. Each line is read as a sequence of orbital occupations in which all leading 1s and all trailing 0s are ignored; only the remaining part defines the excitation. For readability, we always write the six frontier orbitals HOMO−2, HOMO−1, HOMO, LUMO, LUMO+1, LUMO+2. For example, the α line `1 1 0 1 0 0` of the HL excitation reduces to `0 1`: one electron is moved from the highest occupied to the lowest unoccupied orbital. For H1L1, `1 0 1 0 1 0` reduces to `0 1 0 1`: the electron is moved from the second-highest occupied to the second-lowest unoccupied orbital.

**S1, HOMO → LUMO (HL):** one α electron is moved from the HOMO to the LUMO, and `.UHF` is 0.

```bash
mkdir -p S1/HL && cd S1/HL
cp ../../struc.xyz .
cp ../../S0/xtbrestart .
printf "1 1 0 1 0 0\n1 1 1 0 0 0\n" > .OCC
echo 0 > .UHF

xtb_ST-gxtb struc.xyz --gxtb $gxtbPARAM --mom .OCC > xtb.out
```

`.OCC` for S1 (HL):

```
1 1 0 1 0 0
1 1 1 0 0 0
```

This is a single open-shell determinant with one unpaired α and one unpaired β electron. It is a spin-mixed "broken-symmetry" singlet, so its ⟨S²⟩ is close to 1 rather than 0. The ⟨S²⟩ value is printed in `xtb.out`. It can be used to detect collapsed solutions and for an approximate spin projection (Yamaguchi).

**T1, HOMO → LUMO (HL):** the β electron in the HOMO is flipped into the α LUMO, and `.UHF` is 2.

```bash
mkdir -p T1/HL && cd T1/HL
cp ../../struc.xyz .
cp ../../S0/xtbrestart .
printf "1 1 1 1 0 0\n1 1 0 0 0 0\n" > .OCC
echo 2 > .UHF

xtb_ST-gxtb struc.xyz --gxtb $gxtbPARAM --mom .OCC > xtb.out
```

`.OCC` for T1 (HL):

```
1 1 1 1 0 0
1 1 0 0 0 0
```

Other excitations, such as HOMO−1 → LUMO (H1L) or HOMO → LUMO+1 (HL1), are set up the same way by moving the hole and the particle within the `.OCC` file. For S–T gaps, we advise testing all four single excitations within the "2×2" window (HL, H1L, HL1, H1L1) and taking the lowest converged, non-collapsed solution.

### 1.3 Reading the results

The total energy is printed at the end of `xtb.out`:

```
| TOTAL ENERGY             -517.303800640747 Eh   |
```

The spin contamination is printed in the table:

```
Spin contamination:
--------------------------------------------------------
            <S**2>   expected <S**2>     contamination
--------------------------------------------------------
          1.079791          0.000000          1.079791
--------------------------------------------------------
```

Excitation energies follow from energy differences, with 1 E<sub>h</sub> = 27.2114 eV:

- E(S1) = E<sub>S1</sub> − E<sub>S0</sub>
- E(T1) = E<sub>T1</sub> − E<sub>S0</sub>
- ΔE<sub>ST</sub> = E<sub>S1</sub> − E<sub>T1</sub>

---

## 2. QE calculations (N+1 / N−1)

The anion and the cation are each computed as an open-shell doublet ground state.

**N+1 (anion doublet):**

```bash
mkdir N+1 && cd N+1
cp ../struc.xyz .
echo -1 > .CHRG
echo 1  > .UHF

xtb_ST-gxtb struc.xyz --gxtb $gxtbPARAM --spinpol > xtb.out
```

**N−1 (cation doublet):**

```bash
mkdir N-1 && cd N-1
cp ../struc.xyz .
echo 1 > .CHRG
echo 1 > .UHF

xtb_ST-gxtb struc.xyz --gxtb $gxtbPARAM --spinpol > xtb.out
```

An unrestricted calculation is automatically triggered by `.UHF` = 1, but we still advise using `--spinpol`.
The frontier orbital energies of these two doublets are then used to estimate the excitation energies (as described in the manuscript).

---

## 3. Implicit solvation (CPCM)

Any of the calculations above can be run in implicit solvent by adding `--cpcm` with the dielectric constant ε of the solvent:

```bash
xtb_ST-gxtb struc.xyz --gxtb $gxtbPARAM --spinpol --cpcm $eps > xtb.out           # S0, N+1, N-1
xtb_ST-gxtb struc.xyz --gxtb $gxtbPARAM --mom .OCC --cpcm $eps > xtb.out          # S1, T1
```

In a ΔSCF calculation, the ground state and the excited states must use the same solvent. The excited state should start from the `xtbrestart` of the solvated ground state. Each state is solvated self-consistently, which means the solvent is in equilibrium with that state.

---

## 4. Examples in this repository

Note: In all following calculation folders, a `.xc_param` file is provided to document how the exchange block in the g-xTB parameter file was set for a given calculation.

### INVEST15, system 001: ΔSCF with AX120-g-xTB

This is a gas-phase ΔAX120-g-xTB calculation. It contains the ground state (section 1.1) and the S1 and T1 excited states (section 1.2), all at the same structure.

### MR-TADF, system 13: QE with FX250-g-xTB

This is a gas-phase QE-FX250-g-xTB calculation. It contains the N+1 and N−1 doublets from section 2.

### STGABS27, system 5: ΔSCF and QE with CPCM, on S1 and T1 structures

These calculations use `--cpcm $eps` with the solvent's dielectric constant (section 3). Separate optimized S1 and T1 structures are provided, and both approaches are run on each of them:

- **ΔSCF:** for each structure, the ground state is computed first at that structure. The excited state is then computed from that ground state's `xtbrestart`: S1 at the S1 structure and T1 at the T1 structure.
- **QE:** the N+1 and N−1 doublets are computed at the S1 structure and at the T1 structure, but we advise extracting the S1 energy from the calculation on the S1 structure and the T1 energy from the calculation on the T1 structure.

