# BBB-Permeability-Prediction
Predicts blood–brain barrier permeability and logBB using an ensemble of machine learning models, and explores analogs with improved predicted values.

# Predicting Blood–Brain Barrier Properties with Machine Learning

This project uses machine learning to predict whether a molecule is labeled as crossing the blood–brain barrier (BBB) and to estimate its **logBB**, a measure of its brain-to-plasma distribution. It also generates candidate analogs through small molecular substitutions and identifies those predicted to have better BBB-related properties.

The models were trained on the [Blood–Brain Barrier Database (B3DB)](https://github.com/theochem/B3DB), created by Fanwang Meng, Yang Xi, Jinfeng Huang, and Paul W. Ayers. The full dataset citation is below.

> **Research prototype:** All predictions are computational estimates. This project does not demonstrate that proposed molecules cross the BBB better, retain biological activity, are safe, or can be synthesized.

## Research question

**How well can an ensemble of machine-learning models predict BBB classification and logBB from B3DB, and can it help identify structurally similar analogs with higher predicted BBB-related properties?**

[Results](#results) · [Analog experiment](#exploratory-analog-experiment) · [Run in Colab](#run-the-prediction-notebook-in-google-colab) · [Dataset credit](#dataset-credit-and-citations)

## Project at a glance

1. Clean and standardize the molecular structures in B3DB.
2. Split molecules into training, validation, and test sets by their core structures.
3. Train XGBoost, a multi-task neural network, and a multi-task graph neural network (GNN).
4. Average their predictions to form an ensemble.
5. Generate candidate analogs using small molecular substitutions, then identify those that are structurally similar to their parent and have higher predicted BBB+ scores and logBB values.

The analog experiment is separate from model training. It is an exploratory application of the predictions, not proof of improved brain penetration. REINVENT4 and reinforcement learning are **not** included.

## The data

B3DB collects BBB-related measurements from published sources. The files used in this project contain **7,807 classification rows** and **1,058 logBB rows**. A BBB+ or BBB− label is a reported category; logBB is a numerical measure of the ratio of total drug concentration in brain and plasma. Not all molecules have both labels.

Molecular structures are represented as **SMILES**, a text format for molecules. The pipeline standardizes the SMILES, removes invalid entries, and matches labels by standardized molecular identity. It selects a fragment parent and uncharges molecules; this choice can combine forms that differ experimentally. No explicit tautomer canonicalization is performed. Conflicting duplicate labels are excluded for the affected task. After cleaning and joining, the run contained **7,809 unique standardized structures**, including **1,051 with both labels**.

B3DB measurements come from multiple sources and conditions. A higher logBB does not necessarily mean higher unbound drug exposure at the desired brain target or better clinical effects.

## Models and evaluation

| Model | What it uses | Tasks |
|---|---|---|
| XGBoost | Molecular fingerprints and calculated chemical properties | Separate classification and regression models |
| Multi-task MLP | The same fingerprint and property features | Both tasks in one neural network |
| Multi-task GNN | A molecular graph of atoms and bonds | Both tasks in one neural network |
| Three-model ensemble | The average of the three models' predictions | Both tasks |

A **scaffold split** groups molecules by their core structure before dividing them into training, validation, and test sets. Training fits the models; validation helps choose when to stop training the neural networks; the test set provides a held-out evaluation. Acyclic molecules have no standard scaffold and are grouped by molecular identity, so related acyclic structures can still appear in different splits.

## Results

These results are from one Google Colab run with random seed 42. The test set contained **1,264 molecules with classification labels** and **204 with measured logBB**. The GNN was added after the earlier test results had already been inspected, so its comparison with the earlier models is exploratory.

| Model | Classification accuracy | Balanced accuracy | ROC-AUC | logBB MAE |
|---|---:|---:|---:|---:|
| XGBoost | 81.9% | 80.9% | 0.901 | 0.420 |
| Multi-task MLP | 82.8% | 81.6% | 0.893 | 0.477 |
| Two-model ensemble: XGBoost + MLP | 83.3% | 82.4% | 0.905 | 0.427 |
| Multi-task GNN | 80.1% | 78.4% | 0.886 | 0.446 |
| **Three-model ensemble** | **84.0%** | **82.6%** | **0.913** | **0.415** |

Classification accuracy uses a 0.5 cutoff. It was calculated from the saved test predictions; the three-model ensemble correctly classified **1,062 of 1,264** molecules. The other metrics are saved in the run's `metrics.json` and `gnn_metrics.json` files.

- **Accuracy:** percentage of test molecules classified correctly.
- **Balanced accuracy:** averages the model's accuracy on BBB+ and BBB− molecules separately.
- **ROC-AUC:** measures how well the model ranks BBB+ molecules above BBB− molecules; higher is better.
- **logBB MAE:** average absolute difference between predicted and measured logBB; lower is better.

On this split, the three-model ensemble performed slightly better than the two-model ensemble on these measures. This is a single exploratory run without confidence intervals or independent external validation; it does not establish a general improvement. The BBB+ scores are not calibrated probabilities of clinical outcomes.

## Exploratory analog experiment

The project also examined small changes to existing BBB− molecules. First, the saved Colab predictions were checked on **eight measured test-set pairs** that shared a molecular core and differed by a small fragment. The three-model ensemble correctly predicted which member had the higher measured logBB in **five of eight pairs**. This sample is too small to establish pairwise accuracy.

A separate demonstration used **locally trained models** to apply simple substitution rules to seven BBB− starting molecules. It produced ten candidate analogs; five passed the demonstration filter: a molecular similarity score of at least 0.5 and both a higher predicted BBB+ score and a higher predicted logBB than their parent. These are predictions, not measured improvements. Some changes are simple substitutions rather than established bioisosteric replacements, and several candidates are dissimilar to the model's training molecules. The Colab predictions and local models are distinct runs because their software versions differed.

See the [analog experiment report](prototype/analog_results/README.md), [measured-pair results](prototype/analog_results/measured_test_pairs.csv), and [candidate comparison](prototype/analog_results/analog_comparison.csv) for details and limitations.

## Run the prediction notebook in Google Colab

The notebook depends on separate Python scripts and data files; **uploading the notebook alone is not enough**.

1. Download [BBB_GNN_Colab.ipynb](BBB_GNN_Colab.ipynb) and open it in [Google Colab](https://colab.research.google.com/) using **File → Upload notebook**.
2. Prepare the companion file `BBB_GNN_Colab_Package.zip` containing the files listed below. A copy of this ZIP was used for the reported Colab run; it is not tracked by Git in this project.
3. Run the notebook cells in order. When prompted, upload the companion ZIP.
4. Optionally select a GPU under **Runtime → Change runtime type**. A CPU also works; the reported Colab run used CPU.
5. Download the output ZIP from the final cell. It contains model files, predictions, metrics, and the data audit.

The companion ZIP must preserve these paths:

```text
code/
  B3DB_classification_extended.tsv.gz
  B3DB_regression_extended_real.tsv.gz
prototype/
  bbb.py
  gnn.py
  requirements.txt
  example_molecules.csv
  test_bbb.py
  test_gnn.py
```

From the project root, you can create the companion ZIP with Python:

```bash
python -m zipfile -c BBB_GNN_Colab_Package.zip \
  code/B3DB_classification_extended.tsv.gz \
  code/B3DB_regression_extended_real.tsv.gz \
  prototype/bbb.py prototype/gnn.py prototype/requirements.txt \
  prototype/example_molecules.csv prototype/test_bbb.py prototype/test_gnn.py
```

The data files used for this run came from B3DB. Their SHA-256 hashes are saved in the output's `data_audit.json`, because the B3DB repository may be updated. The notebook installs the dependencies listed in `prototype/requirements.txt`; they are not pinned, so later software versions can produce different results or require adjustments.

The analog experiment is separate from the notebook and has its own [instructions](prototype/analog_results/README.md). Saved Python model files can be sensitive to library versions; retrain them in the target environment when necessary. Load serialized model files only from a source you trust.

## Files

| File or folder | Purpose |
|---|---|
| `BBB_GNN_Colab.ipynb` | Notebook for training and evaluating the prediction models |
| `prototype/bbb.py` | Data preparation, XGBoost, MLP, and baseline ensemble |
| `prototype/gnn.py` | GNN training, evaluation, and prediction |
| `prototype/measured_pairs.py` | Exploratory evaluation of measured molecular pairs |
| `prototype/design_analogs.py` | Simple substitution demonstration |
| `prototype/analog_results/` | Analog report and CSV results |
| `prototype/requirements.txt` | Python dependencies |

## Limitations

- The results use **one scaffold split**; repeated splits and an independent dataset are needed to better understand generalization.
- Only a subset of B3DB has measured logBB, and measurements come from different experimental sources.
- The GNN and three-model ensemble were evaluated after earlier test results were inspected.
- The project does not compare multi-task models with equivalent single-task neural networks, so it cannot establish that multi-task learning improved performance.
- Analog predictions are not experimental validation. Toxicity, target activity, synthetic feasibility, and true brain exposure were not established.
- This project is for research and education, not clinical or drug-development decisions.

## Dataset credit and citations

The B3DB dataset was created by **Fanwang Meng, Yang Xi, Jinfeng Huang, and Paul W. Ayers**. The [official B3DB repository](https://github.com/theochem/B3DB) provides the data and describes its CC0 license. It requests the following citations:

1. Meng, F., Xi, Y., Huang, J., & Ayers, P. W. (2021). **A curated diverse molecular database of blood-brain barrier permeability with chemical descriptors.** *Scientific Data, 8*, 289. [https://doi.org/10.1038/s41597-021-01069-5](https://doi.org/10.1038/s41597-021-01069-5).
2. Meng, F., Chen, J., Collins-Ramirez, J. S., & Ayers, P. W. **B3clf: A Resampling-Integrated Machine Learning Framework to Predict Blood-Brain Barrier Permeability.** *ChemRxiv* preprint. [https://doi.org/10.26434/chemrxiv-2025-xschc](https://doi.org/10.26434/chemrxiv-2025-xschc).

Please also credit the original authors and check the applicable licenses when reusing any additional datasets or software.
