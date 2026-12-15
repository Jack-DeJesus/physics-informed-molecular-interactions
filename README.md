# Physics-Informed Molecular Interactions

Jackson De Jesus · PHY4936 final project · Fall 2026

This project tests whether explicit long-range physics helps a neural network predict interaction energies for pairs of biomolecular fragments. It compares a local model with a 4.5 Å cutoff against an augmented model with Coulomb and damped dispersion terms. Both models train on close-contact dimers from a subset of DES370K, using CCSD(T) interaction energies as targets.

## Results

Mean absolute error in kcal/mol, from the saved notebook run.

| Test set | Local model | Physics-augmented model |
| --- | ---: | ---: |
| Near pairs | 0.373 | 0.241 |
| Far pairs | 0.437 | 0.113 |
| Far neutral pairs | 0.249 | 0.080 |
| Far charged pairs | 2.047 | 0.397 |

The physics-augmented model reduced mean absolute error by about 74% on far pairs and 81% on far charged pairs. Its Coulomb term had a Pearson correlation of 0.993 with the reference SAPT0 electrostatic component. Training used the total interaction energy as the target.

![Line chart comparing both models’ mean absolute error by distance. The physics-augmented model has lower error across the plotted distance bins.](figures/error-by-distance.png)

## Run the notebook

Open [the project notebook](JackDeJesusFinalProjects.ipynb) to read the analysis and view the saved plots. To rerun the experiments locally, execute these commands from the repository root.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab JackDeJesusFinalProjects.ipynb
```

Run the cells from top to bottom. The setup cell downloads and extracts the [DES370K dataset](https://zenodo.org/records/5676266) into the project directory. The archive and extracted CSV together use about 530 MiB.
