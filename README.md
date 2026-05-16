# rice-type-classification
Machine learning project to classify rice types
# Rice Type Classification 

This repository contains a machine learning pipeline designed to classify rice types using a custom neural network architecture. Originally developed in Google Colab, this project provides an end-to-end workflow from data ingestion and preprocessing to model training and evaluation.

## Project Overview

The goal of this project is to accurately classify rice varieties based on their geometric and morphological features. Leveraging a feedforward neural network, the model learns to identify complex patterns within the dataset to yield highly accurate binary classifications.

## Dataset

* **Source:** The project uses the `mssmartypants/rice-type-classification` dataset sourced directly from Kaggle.
* **Features:** The dataset includes numerical features such as Area, MajorAxisLength, MinorAxisLength, Eccentricity, ConvexArea, EquivDiameter, Extent, Perimeter, Roundness, and AspectRatio.
* **Preprocessing:** * The `id` column is dropped, and any missing values (NaNs) are removed.
    * All features are normalized by dividing each value by the absolute maximum of its respective column to ensure stable training.
    * The data is split into 70% training, 15% validation, and 15% test sets.

## Technologies Used

* **Language:** Python 3
* **Deep Learning Framework:** PyTorch (`torch`, `torch.nn`, `torch.optim`)
* **Data Manipulation & Analysis:** Pandas, NumPy
* **Machine Learning Tools:** Scikit-learn (`train_test_split`, `accuracy_score`)
* **Visualization:** Matplotlib

## Model Architecture & Training

The model is built using PyTorch and consists of a standard feedforward neural network optimized for tabular data:
* **Input Layer:** 10 features mapping to 29 hidden nodes.
* **Hidden Activation:** ReLU (Rectified Linear Unit).
* **Output Layer:** 29 nodes mapping to 1 output node with a Sigmoid activation function for binary classification.
* **Optimizer:** Adam Optimizer with a learning rate of `1e-3`.
* **Loss Function:** Binary Cross Entropy Loss (`BCELoss`).

The model is trained over 20 epochs using a batch size of 8, achieving a validation accuracy of over 99%.

## Installation & Setup

To run this project locally, ensure you have Python installed, then follow these steps in your terminal (such as Git Bash):

**Clone the repository:**
   ```bash
   git clone [https://github.com/Youssef-AMARZOU/rice-type-classification.git](https://github.com/Youssef-AMARZOU/rice-type-classification.git)
   cd rice-type-classification 

### Install the required dependencies:
You will need to install the libraries used in the notebook. You can install them via pip:

pip install torch torchsummary pandas numpy scikit-learn matplotlib opendatasets

run it:
jupyter notebook rice_type_classification.ipynb
