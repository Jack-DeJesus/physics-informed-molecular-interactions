# Physics-Informed Molecular Interactions

Jackson De Jesus · PHY4936 final project · Fall 2026

For this project, I wanted to see if adding long range physics inspired by D. E. Shaw Research (https://arxiv.org/abs/2612.04288) would help a neural network predict how strongly two biomolecular fragments interact. I started with a Behler–Parrinello style MLP with a 4.5 Å cutoff, then built a second version that adds Coulomb and damped dispersion terms. I trained both models on close contact dimers from DES370K using CCSD(T) interaction energies as the targets. Then I tested them on dimers that were farther apart to see how well each model held up. On those pairs, adding the physics terms brought the mean absolute error down from 0.437 to 0.113 kcal/mol.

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
