# `xtb_ST-gxtb` binary

The archive `release-xtb_ST-gxtb.tar` contains the `xtb_ST-gxtb` binary used to perform the g-xTB excited-state calculations (ΔSCF and QE), together with the g-xTB parameter file `gxtb-030926-release.toml`.

## Setup

Unpack the archive and make the binary available on your `PATH`:

```bash
tar -xJf release-xtb_ST-gxtb.tar.xz
export PATH=/path/to/xtb_ST-gxtb/directory:$PATH
export gxtbPARAM=/path/to/gxtb-030926-release.toml
export OMP_NUM_THREADS=2
export OMP_STACKSIZE=2G
```

`OMP_NUM_THREADS` sets the number of threads, and `OMP_STACKSIZE` sets the stack size per thread (increase it if larger molecules crash).

## Usage

The parameter file is always passed with `--gxtb`. Charge, number of unpaired electrons and excited-state occupations are read from the files `.CHRG`, `.UHF` and `.OCC` in the working directory.

```bash
xtb_ST-gxtb struc.xyz --gxtb $gxtbPARAM --spinpol > xtb.out              # ground state, N+1, N-1
xtb_ST-gxtb struc.xyz --gxtb $gxtbPARAM --mom .OCC > xtb.out             # ΔSCF excited state (S1, T1)
xtb_ST-gxtb struc.xyz --gxtb $gxtbPARAM --spinpol --cpcm $eps > xtb.out  # with CPCM solvation
```

AX and FX variants of g-xTB are obtained by editing the `[exchange]` section of a copy of the parameter file.

A detailed description of the ΔSCF and QE workflows, the control files, the AX/FX parameter files and the example calculations is given in the README of the gxtb_examples folder.
