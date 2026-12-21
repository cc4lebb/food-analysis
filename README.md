# Food Image Nutrition Analysis

<!-- TODO: replace with your repo name / one-line pitch -->
For those with diabetes or dietary restrictions, food logging and dietary monitoring carbohydrate (carb) intake is essential for managing blood glucose levels.

This project aims to predict carbohydrate class and nutrient content (carbs, protein, fat, fibre, energy) from food photographs using hand-crafted image features with a Random Forest and a Keras MLP.

## Overview

This project works with the **DFoodTJ-F-Nutr** dataset, where each image row contains a measured food weight and nutrient targets. Images are converted into four feature sets: resized pixel values, HSV colour histograms, HOG descriptors and Hu moments, where each are combined with `weight_g` and used for:

- **Classification** - `carb_class` (0 = under 30 g carbs, 1 = 30 g or more)
- **Regression** - `carbs_g`, `protein_g`, `fat_g`, `fibre_g`, `energy_kcal`

Two model families are compared: a Random Forest baseline and a shallow neural network, with a regularised variant to reduce overfitting.

The underlying challenge lies in accurately predicting from photos of foods which may contain different ingredients or taking various appearances because of the image.

## Repository structure

```
.
├── Dataset/                 # local dataset, not committed (see below)
├── notebooks/
│   ├── 01_dataset_exploration.ipynb
│   ├── 02_random_forest.ipynb
│   ├── 03_neural_network_baseline.ipynb
│   └── 04_neural_network_regularised.ipynb
├── requirements.md
└── README.md
```

## Dataset

The dataset is **not included in this repository** due to its size and usage conditions. To run the notebooks, place it in a local `Dataset/` folder at the repository root:

```
Dataset/
├── images/                # RGB food photographs
├── train.csv
├── validation.csv
├── data_dictionary.csv
└── README.md
```

`Dataset/` is gitignored. Notebooks load it through the relative path `../Dataset/...`.

## Setup

1. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   ```

2. Install the dependencies listed in [`requirements.md`](requirements.md):

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn scikit-image opencv-python Pillow tensorflow imutils jupyter
   ```

3. Launch Jupyter from the repository root and open the notebooks in order:

   ```bash
   jupyter notebook
   ```

## Notebooks

| Notebook | Contents |
| --- | --- |
| `01_dataset_exploration.ipynb` | Image resolution and orientation audit of the dataset |
| `02_random_forest.ipynb` | Feature extraction, carb-class classification, nutrient regression with Random Forest |
| `03_neural_network_baseline.ipynb` | Baseline Keras MLP for multi-target regression |
| `04_neural_network_regularised.ipynb` | MLP with L2 regularisation and dropout |

## Results

The training file (1,855 images) was split 80/20 into an internal train/test set: 1,484 training images and 371 test images. The supplied validation set (600 images) was kept separate. Test figures below refer to the internal hold-out; validation figures use the supplied validation split.

### Regression results and comparison

| Model | Split | MAE | RMSE | R² |
| --- | --- | --- | --- | --- |
| Random Forest | Validation | 19.76 | 50.45 | 0.648 |
| Random Forest | Test | **17.74** | **49.87** | **0.717** |
| MLP (baseline) | Validation | 24.62 | 61.80 | 0.489 |
| MLP (baseline) | Test | 23.03 | 62.43 | 0.572 |
| MLP (regularised) | Validation | 24.69 | 61.05 | 0.551 |
| MLP (regularised) | Test | 23.60 | 62.81 | 0.600 |

### Classification results (Random Forest, test)

| Metric | Score |
| --- | --- |
| Accuracy | 0.981 |
| Balanced accuracy | 0.970 |
| Macro F1 | 0.98 |
| F1, class 0 (< 30 g carbs) | 0.97 |
| F1, class 1 (≥ 30 g carbs) | 0.99 |

### Random Forest - test performance by target

| Target | MAE | RMSE | R² |
| --- | --- | --- | --- |
| `carbs_g` | 6.47 | 9.71 | 0.90 |
| `protein_g` | 3.80 | 5.61 | 0.70 |
| `fat_g` | 7.09 | 11.49 | 0.48 |
| `fibre_g` | 0.71 | 1.26 | 0.70 |
| `energy_kcal` | 70.64 | 110.35 | 0.79 |

### Neural networks - validation R² by target

| Target | Baseline MLP | Regularised MLP |
| --- | --- | --- |
| `carbs_g` | 0.66 | 0.70 |
| `protein_g` | 0.50 | 0.55 |
| `fat_g` | 0.20 | 0.32 |
| `fibre_g` | 0.43 | 0.53 |
| `energy_kcal` | 0.65 | 0.66 |

### Key findings

- The Random Forest was the strongest overall regressor, with test R² 0.717 and MAE 17.74, outperforming both neural networks.
- Carbohydrate classification was highly accurate (balanced accuracy 0.970); class 0 recall of 0.94 was the main source of error.
- L2 regularisation plus dropout narrowed the train/validation gap for the MLP and improved validation R² from 0.489 to 0.551, but it still did not beat the Random Forest.
- `fat_g` was consistently the hardest nutrient to predict (best R² 0.48), while `carbs_g` and `energy_kcal` were the easiest.
- Prediction quality depended strongly on image type: on the validation set, individual-food images reached MAE 11.99 g (R² 0.45) versus MAE 24.73 g (R² 0.21) for multiple-food images.

## Evaluation notes

- The supplied train/validation split is kept unchanged to avoid data leakage.
- Scikit-learn scalers are fitted on the training split only.
- `weight_g` is a permitted input; all nutrient columns are targets only.

## Acknowledgements

<!-- TODO: add the dataset citation/attribution and any unit/module details required by your brief -->

Dataset: DFoodTJ-F-Nutr.

## License

This repository contains coursework submitted for **Artificial Intelligence 1 at Edith Cowan University**. All rights are reserved by the author. No permission is granted to copy, reuse, or submit this code, in whole or in part, as part of assessed work, including for the same unit.

The DFoodTJ-F-Nutr dataset is not included in this repository and is not covered by this notice; it remains subject to the attribution and usage conditions set out in the unit challenge brief.
