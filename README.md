# BBB Permeability Prediction

This project uses machine learning to predict whether a molecule is labeled as crossing the blood–brain barrier (BBB) and to estimate its **logBB**, a measure of brain-to-plasma drug distribution. It also explores how the predictions apply to glioblastoma drugs and similar molecules.

## Research question

**Can an ensemble of machine-learning models predict BBB classification and logBB, and help explore glioblastoma drugs and their analogs?**

## What the project does

1. Cleans molecular structures and labels from the Blood–Brain Barrier Database (B3DB).
2. Splits the molecules into training, validation, and test sets based on their core structures.
3. Trains XGBoost, a multi-task neural network (MLP), and a multi-task graph neural network (GNN).
4. Combines the models' predictions into an ensemble and compares their results.
5. Examines predictions for temozolomide (TMZ), carmustine, and lomustine, as well as a published TMZ analog, mitozolomide.
6. Explores small substitutions to other molecules and reports whether their predicted BBB-related values improve.

## Results

In an earlier Google Colab run, the three-model ensemble achieved **84.0% classification accuracy** on 1,264 held-out test molecules. Its average logBB prediction error was **0.415 logBB units** on 204 test molecules. These are results from one split; your run may differ slightly.

The drug comparison illustrates both strengths and limitations: the model matched the B3DB labels for TMZ and carmustine but not lomustine. TMZ was included in training, so its prediction was not an independent test.

In one local run, the model predicted lower BBB-related values for mitozolomide than for TMZ. Mitozolomide is an existing research compound, not a newly discovered drug. Clinical studies reported serious blood-related toxicity. [Published structural comparison](https://pubmed.ncbi.nlm.nih.gov/1527789/) · [Clinical study](https://pubmed.ncbi.nlm.nih.gov/2544429/)

## Run in Google Colab

1. Open [BBB_Prediction_Final.ipynb](BBB_Prediction_Final.ipynb) in [Google Colab](https://colab.research.google.com/).
2. Select **Runtime → Run all**.
3. The notebook trains the models and displays the results. A GPU is optional.

The notebook contains the necessary code and B3DB SMILES and labels. **No ZIP file or separate data upload is needed.** Internet access may be needed to install missing packages. Training can take several minutes. Results can be downloaded individually from Colab's **Files** sidebar.

## Limitations

- The results come from one scaffold split and have not been independently validated. Earlier test results were inspected before the GNN was added.
- The dataset contains measurements from different sources; only some molecules have measured logBB values.
- BBB+ scores and logBB values are predictions, not proof of brain penetration. The model does not assess drug safety, anticancer activity, or clinical outcomes.
- The analog experiments are exploratory and do not prove that any change produces a better drug.

## Data source and credit

This project uses the [Blood–Brain Barrier Database (B3DB)](https://github.com/theochem/B3DB), created by **Fanwang Meng, Yang Xi, Jinfeng Huang, and Paul W. Ayers**. The B3DB repository distributes its data under CC0 and requests the following citations:

1. Meng, F., Xi, Y., Huang, J., & Ayers, P. W. (2021). *A curated diverse molecular database of blood-brain barrier permeability with chemical descriptors.* Scientific Data, 8, 289. [DOI: 10.1038/s41597-021-01069-5](https://doi.org/10.1038/s41597-021-01069-5).
2. Meng, F., Chen, J., Collins-Ramirez, J. S., & Ayers, P. W. *B3clf: A Resampling-Integrated Machine Learning Framework to Predict Blood-Brain Barrier Permeability.* ChemRxiv preprint. [DOI: 10.26434/chemrxiv-2025-xschc](https://doi.org/10.26434/chemrxiv-2025-xschc).
