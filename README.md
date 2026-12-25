A Google Colab notebook that relaxes diamond-cubic **Si** and **Ge** and zinc-blende **GaAs**, then calculates and compares their phonon dispersions and densities of states (DOS) using [MatterSim](https://github.com/microsoft/mattersim) and Phonopy.

## Overview

The notebook performs the following steps:

1. **Install dependencies** (`mattersim`, `phonopy`, `ase`, and `h5py`).
2. **Build and relax structures** starting from perturbed 2-atom primitive cells, symmetrizing them to preserve space groups (227 for Si/Ge, 216 for GaAs).
3. **Visualize crystal structures** as 8-atom conventional cubic cells.
4. **Calculate phonons** using a 4 × 4 × 4 supercell (128 atoms) and 0.01 Å displacement (no non-analytical correction).
5. **Compare results** numerically (at Γ, X, and L against experimental data) and graphically.
6. **Export outputs** (relaxed `.cif` files, `frequencies.csv`, and plots) as a `.zip` archive.

## Usage

1. Open the notebook in Google Colab.
2. Select a **GPU runtime** (*Runtime → Change runtime type*).
3. Run **Runtime → Restart session and run all**.

*(Note: A pip warning regarding TensorFlow and `h5py` can be safely ignored.)*

## Results & Visualizations

### Crystal Structures

![Crystal Structures](assets/structures.png) 
*Conventional cubic cells for relaxed Si, Ge, and GaAs.*

### Phonon Dispersion Comparison

![Phonon Dispersion Comparison](assets/comparison_dispersion.png) 
*Phonon dispersion along the $L \rightarrow \Gamma \rightarrow X$ path on a shared frequency scale.*

### Phonon Density of States (DOS)

![Phonon DOS Comparison](assets/comparison_dos.png) 
*Total phonon density of states for Si, Ge, and GaAs.*

## Notes & Limitations

* **No Non-Analytical Correction (NAC):** Because this MatterSim model does not predict Born effective charges or high-frequency dielectric constants, LO–TO splitting at $\Gamma$ for polar GaAs is not captured.
* **Harmonic 0 K Approximation:** Results do not include temperature shifts, linewidths, or lattice thermal conductivity.
