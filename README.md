# Photoelectric Effect Data Lab

A small, step-by-step starter project for analyzing PhET Photoelectric Effect measurements with pandas and matplotlib.

## Project files

- `data/data_percobaan_1_efek_fotolistrik.csv` contains stopping-potential readings for Natrium, Seng, Tembaga, Platinum, and Kalsium at different wavelengths.
- `data/data_percobaan_2_intensitas_arus.csv` contains Natrium current readings at different light intensities.
- `notebooks/01_photoelectric_analysis.ipynb` loads the CSV files, calculates photon and electron energies, compares work functions with reference values, and plots both relationships.

The CSVs are illustrative starter measurements for demonstrating the workflow. Replace them with values recorded from the PhET simulation when doing an experiment. The stopping potential is stored as a negative voltage; the notebook uses its absolute value to calculate maximum kinetic energy.

## Formulas

The notebook uses `h = 6.626 × 10⁻³⁴ J·s`, `c = 3.0 × 10⁸ m/s`, and `e = 1.6 × 10⁻¹⁹ C`:

- Frequency: `f = c / λ`
- Photon energy: `Ef = hf / e` (eV)
- Maximum kinetic energy: `Ek = |V0|` (eV)
- Work function: `W0 = Ef - Ek` (eV)
- Relative error: `|mean W0 - reference W0| / reference W0 × 100%`

Reference work functions used are Natrium (2.36 eV), Seng (4.33 eV), Tembaga (4.70 eV), Platinum (6.35 eV), and Kalsium (2.90 eV).

## Roadmap

1. Replace or extend the example CSV data with measurements from the simulation.
2. Review the calculations, work-function comparison, and plots in the notebook.
3. Add further analysis and validation of experimental uncertainty.
4. Explore machine-learning experiments in a later step.
5. Consider a Streamlit app in a later step.

To run the notebook, install Jupyter, pandas, and matplotlib, then open `notebooks/01_photoelectric_analysis.ipynb`.
