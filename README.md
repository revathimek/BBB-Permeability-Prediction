# BBB Permeability Prediction

This project uses machine learning to predict whether a molecule is labeled as crossing the blood–brain barrier (BBB) and to estimate its **logBB**, a measure of brain-to-plasma drug distribution. It also uses the models to explore glioblastoma drugs and molecular analogs.

## Research question

**Can an ensemble of machine-learning models predict BBB classification and logBB, and help explore glioblastoma drugs and their analogs?**

## How the project works

1. **Load and clean the data.** The notebook uses molecular structures and labels from the Blood–Brain Barrier Database (B3DB).
2. **Split the molecules.** It groups molecules by their core structures into training, validation, and test sets.
3. **Train three models.** XGBoost, a multi-task neural network (MLP), and a multi-task graph neural network (GNN) learn to predict BBB-related values.
4. **Compare predictions.** An ensemble averages the three models' predictions and is evaluated against the test data.
5. **Explore an application.** The notebook compares predictions for glioblastoma drugs and examines a published TMZ analog and other small molecular changes.

The models use molecular features calculated from SMILES, a text representation of chemical structures. The MLP and GNN learn the classification and logBB tasks together; XGBoost uses separate models for the two tasks.

## Results

In an earlier Google Colab run, the three-model ensemble achieved **84.0% classification accuracy** on 1,264 held-out test molecules. Its **mean absolute logBB error was 0.415** on 204 test molecules. Results can vary slightly between runs.

| Measurement | Meaning |
|---|---|
| Accuracy | Percentage of test molecules classified correctly as BBB+ or BBB−. |
| Balanced accuracy | Accuracy for BBB+ and BBB− averaged separately, giving each class equal weight. |
| ROC-AUC | How well the model ranks BBB+ molecules above BBB− molecules; higher is better. |
| logBB mean absolute error | Average difference between predicted and measured logBB; lower is better. |

## Glioblastoma case study

The notebook compares predictions for **temozolomide (TMZ), carmustine, and lomustine** with their B3DB labels. In the earlier Colab run, the model matched the labels for TMZ and carmustine but not lomustine. TMZ was part of the training set, so its prediction was not an independent test.

It also compares TMZ with **mitozolomide**, a previously studied chemical relative. In one local run, the model predicted lower BBB-related values for mitozolomide than for TMZ. This does not prove that either molecule has better actual brain penetration or clinical effects. Mitozolomide has a history of serious blood-related toxicity. [Published structural comparison](https://pubmed.ncbi.nlm.nih.gov/1527789/) · [Clinical study](https://pubmed.ncbi.nlm.nih.gov/2544429/)

## How to run the notebook

1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Open notebook → GitHub**.
3. Enter `https://github.com/revathimek/BBB-Permeability-Prediction` and select **BBB_Prediction_Final.ipynb**.
4. Select **Runtime → Run all** and wait for training to finish. A GPU is optional.
5. Review the model results, drug comparison, and analog analysis in the notebook.

The notebook contains the code and the B3DB SMILES and labels needed for this project. **No separate ZIP or data upload is needed.** Colab may need internet access to install missing packages, and training can take several minutes. To keep an output, open Colab's **Files** sidebar and download it from the `bbb_colab_work/prototype` folder.

You can also download [BBB_Prediction_Final.ipynb](BBB_Prediction_Final.ipynb) and open it in Colab using **File → Upload notebook**.

## Limitations

- The results come from one scaffold split and have not been independently validated. Earlier test results were inspected before the GNN was added.
- B3DB combines measurements from different sources, and only some molecules have measured logBB values.
- BBB+ scores and logBB values are predictions, not proof of actual brain penetration. The models do not assess safety, anticancer activity, or clinical outcomes.
- The analog experiments are exploratory and do not show that any change produces a better drug. The project does not include reinforcement learning.

## Dataset credit

This project uses the [Blood–Brain Barrier Database (B3DB)](https://github.com/theochem/B3DB), created by **Fanwang Meng, Yang Xi, Jinfeng Huang, and Paul W. Ayers**. The B3DB repository distributes its data under CC0 and requests these citations:

1. Meng, F., Xi, Y., Huang, J., & Ayers, P. W. (2021). *A curated diverse molecular database of blood-brain barrier permeability with chemical descriptors.* Scientific Data, 8, 289. [DOI: 10.1038/s41597-021-01069-5](https://doi.org/10.1038/s41597-021-01069-5).
2. Meng, F., Chen, J., Collins-Ramirez, J. S., & Ayers, P. W. *B3clf: A Resampling-Integrated Machine Learning Framework to Predict Blood-Brain Barrier Permeability.* ChemRxiv preprint. [DOI: 10.26434/chemrxiv-2025-xschc](https://doi.org/10.26434/chemrxiv-2025-xschc).
