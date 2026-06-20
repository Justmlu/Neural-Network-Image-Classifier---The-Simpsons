#Mlungisi Zulu

README
CSC2042S – Assignment 2

Perceptron Image Classification on Simpsons-MNIST

Project Overview

This project extends the perceptron algorithm from binary to multi-class classification using a one-vs-rest strategy. The model was trained and evaluated on the Simpsons-MNIST dataset, which contains images of 10 Simpsons characters in both grayscale and RGB formats.

Two models were implemented:

Grayscale Perceptron – trained on grayscale inputs.

RGB Perceptron – trained on RGB inputs.

The project explores data processing, model implementation, hyperparameter tuning, evaluation, and a comparison of RGB vs. grayscale performance.

Files Included

A2.ipynb – Jupyter notebook containing all code, experiments, and results.

A2 updated.pdf – Short report summarising design, tuning, results, and analysis.

README.md – This file, explaining setup and usage.

Requirements

The code requires the following Python libraries:

numpy

Pillow (PIL)

scikit-learn

matplotlib

Ensure you are using Python 3.8+ for compatibility.

Setup & Usage

Download the Simpsons-MNIST dataset from Simpsons-MNIST GitHub
.

Place the dataset in the appropriate folder (train/test with grayscale and RGB images).

Open A2.ipynb in Jupyter Notebook or Jupyter Lab.

Run all cells in order to:

Load and preprocess data.

Train both grayscale and RGB models.

Tune hyperparameters.

Evaluate accuracy, precision, recall, F1, and confusion matrices.

The notebook will output training curves, evaluation metrics, and final results.

Results Summary

RGB model achieved higher accuracy than grayscale, particularly for characters with distinctive colors.

Grayscale model performed comparably for simpler cases but struggled more with visually similar characters.

Evaluation metrics showed reasonable performance overall, but also highlighted misclassifications due to the linear nature of the perceptron.

Future Improvements

Incorporate non-linear models (e.g., kernel methods or neural networks).

Apply more advanced feature extraction or normalization techniques.

Explore additional stopping criteria and regularisation methods.