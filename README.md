Robust Digit Recognition Using Machine Learning

Project Overview

This project focuses on recognizing handwritten digits (0–9) using Machine Learning. The main objective is to investigate how a lightweight machine learning model performs when input images contain noise.

Dataset

- Dataset: Scikit-learn Digits Dataset
- Total Images: 1,797
- Classes: 0–9
- Image Size: 8 × 8 pixels
- Features: 64 per image

Methodology

1. Data preprocessing and normalization.
2. Stratified 60/20/20 train-validation-test split.
3. Baseline Logistic Regression model.
4. Gaussian Noise augmentation.
5. Proposed Logistic Regression model.
6. Clean and noisy image evaluation.
7. Confidence-based ACCEPT/REVIEW prediction.

Models

Baseline Model: Logistic Regression trained using original training images.

Proposed Model: Logistic Regression trained using original and Gaussian-noise-augmented training images.

Validation Results

Model| Clean Accuracy| Noisy Accuracy
Baseline| 97.22%| 91.39%
Proposed| 97.50%| 93.33%

Final Test Results

- Noisy Test Accuracy: 93.33%
- Clean Test Accuracy: [Add measured result]

Research Findings

Gaussian Noise augmentation improved the model's noisy validation accuracy from 91.39% to 93.33%.

This suggests that noise augmentation can improve robustness against noisy input images.

Technologies Used

- Python
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook
- VS Code
- GitHub

How to Run

1. Clone this repository.
2. Install the required libraries.
3. Open the Jupyter Notebook.
4. Run the notebook cells sequentially.

Installation

pip install numpy scikit-learn matplotlib

Limitations

- The dataset contains small 8×8 images.
- Real-world handwriting performance has not been established.
- Only lightweight Logistic Regression was evaluated.
- Further testing on larger real-world datasets is needed.

AI Usage Disclosure

AI tools were used to assist with learning, code explanations, debugging, and documentation. All experimental results were obtained by running the implemented code and should be independently reproducible.

Author

Saiful Islam Saikat

GitHub: https://github.com/saikatsaiful427-dotcom

---

AI4BD Research Assessment – Robust Digit Recognition
Project Notebook

[View Jupyter Notebook](AI4BD_Research_Assessment.ipynb)
