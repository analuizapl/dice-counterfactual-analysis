# Performance Analysis of DiCE: Counterfactual Explanations for Model Interpretability

Counterfactual explanations answer the question: *"What would need to change for the model to make a different decision?"*

This project, developed as my undergraduate thesis, evaluates [DiCE](https://pypi.org/project/dice-ml/) on datasets with different numbers of features and instances, to uncover its strengths and weaknesses and assess its effectiveness in enhancing decision transparency.


📊 Key Findings

Comparison between DiCE's random sampling and genetic algorithm methods, on the 29 datasets with non-zero results for both:

Sparser counterfactuals with random sampling: it changed fewer features in 26 of the 29 datasets.
Size of the difference: the median of the average number of changed features was 2.8 for random sampling and 9.9 for the genetic algorithm.
Effect of dimensionality: the number of changes tended to grow with the number of features, more strongly for the genetic algorithm (Spearman correlation of 0.81, over 35 datasets) than for random sampling (0.54, over 33 datasets).


## 🔬 How It Works
1. A `RandomForestClassifier` is trained on the selected dataset
2. DiCE generates counterfactual examples for the test data
3. The counterfactuals and the execution time are saved to files

## 🚀 Usage
Run the script and use the PySimpleGUI window to select a dataset file.

- The dataset must contain the target (`outcome`) column; all other columns are used as features.
- Keep the dataset in the same directory as the code, or provide the appropriate path.

**Outputs**
- `output.csv`: counterfactual examples, saved in the dataset's directory
- `executiontime.txt`: execution time

## 🗂️ Datasets

<details>
<summary>View all 41 datasets</summary>

| Name | Link |
|---|---|
| Banana | [Link](https://www.kaggle.com/datasets/saranchandar/standard-classification-banana-dataset) |
| Haberman | [Link](https://www.kaggle.com/datasets/gilsousa/habermans-survival-data-set) |
| Banknote | [Link](https://archive.ics.uci.edu/ml/datasets/banknote+authentication) |
| Phoneme | [Link](https://datahub.io/machine-learning/phoneme) |
| Mammographic Masses | [Link](https://archive.ics.uci.edu/ml/datasets/Mammographic+Mass) |
| Room Occupancy | [Link](https://www.kaggle.com/datasets/sachinsharma1123/room-occupancy) |
| Liver Disorders (BUPA) | [Link](https://networkrepository.com/liver-disorders-bupa.php) |
| Vertebral Column | [Link](http://archive.ics.uci.edu/ml/datasets/vertebral+column) |
| Monk | [Link](https://archive.ics.uci.edu/ml/datasets/MONK's+Problems) |
| Diabetes | [Link](https://www.kaggle.com/datasets/mathchi/diabetes-data-set) |
| Employee Future | [Link](https://www.kaggle.com/datasets/tejashvi14/employee-future-prediction) |
| Breast Cancer Coimbra | [Link](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Coimbra) |
| Compass | [Link](https://github.com/adebayoj/fairml/blob/master/doc/example_notebooks/propublica_data_for_fairml.csv) |
| Indian Liver Patient | [Link](https://archive.ics.uci.edu/ml/datasets/ILPD+%28Indian+Liver+Patient+Dataset%29) |
| Magic | [Link](https://archive.ics.uci.edu/ml/datasets/magic+gamma+telescope) |
| Phishing Website | [Link](https://www.kaggle.com/datasets/eswarchandt/phishing-website-detector?select=phishing.csv) |
| Heart Failure | [Link](https://www.kaggle.com/datasets/andrewmvd/heart-failure-clinical-data) |
| Heart Attack | [Link](https://www.kaggle.com/datasets/nareshbhat/health-care-data-set-on-heart-attack-possibility) |
| Eye State Classification EEG | [Link](https://www.kaggle.com/datasets/robikscube/eye-state-classification-eeg-dataset) |
| Australian | [Link](https://www.kaggle.com/datasets/aayushkandpal/credit-card-details-australian-bank) |
| Lung Cancer | [Link](https://www.kaggle.com/datasets/imkrkannan/lung-cancer-dataset-by-staceyinrobert) |
| German Credit | [Link](https://github.com/riccotti/LORE/tree/master/datasets) |
| Price | [Link](https://www.kaggle.com/code/vikramb/mobile-price-prediction/notebook) |
| Twonorm | [Link](https://www.openml.org/search?type=data&sort=runs&id=1507&status=active) |
| KC2 | [Link](https://datahub.io/machine-learning/kc2) |
| Seismic | [Link](https://datahub.io/machine-learning/seismic-bumps) |
| Home Equity | [Link](https://www.kaggle.com/datasets/averkiyoliabev/home-equity-line-of-creditheloc) |
| Default of Credit Card | [Link](https://www.kaggle.com/datasets/uciml/default-of-credit-card-clients-dataset) |
| Smoking | Link unavailable |
| Titanic | [Link](https://www.kaggle.com/datasets/heptapod/titanic) |
| Breast Cancer Wisconsin | [Link](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data) |
| Ionosphere | [Link](https://www.kaggle.com/datasets/jamieleech/ionosphere) |
| Churn | [Link](https://www.kaggle.com/code/avikpaul4u/telco-churn) |
| Horse Colic | [Link](https://www.kaggle.com/datasets/uciml/horse-colic/code) |
| Biodeg | [Link](https://www.kaggle.com/datasets/muhammetvarl/qsarbiodegradation) |
| Student | [Link](https://www.kaggle.com/datasets/larsen0966/student-performance-data-set) |
| Tokyo | [Link](https://www.openml.org/data/download/4965306/tokyo1.arff) |
| Spambase | [Link](https://archive.ics.uci.edu/ml/datasets/spambase) |
| Sonar | [Link](https://github.com/jaredvasquez/RandomForest/blob/master/sonar.all-data.csv) |
| Mushrooms | [Link](https://archive.ics.uci.edu/ml/datasets/mushroom) |
| Splice | [Link](https://www.kaggle.com/datasets/muhammetvarl/splicejunction-gene-sequences-dataset) |

</details>

## 🛠️ Tech Stack
Python · DiCE · scikit-learn · PySimpleGUI
