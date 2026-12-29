# Multi-Class Classification with Neural Networks

## Project Overview

This project explores multi-class classification using a neural network built with TensorFlow and Keras.

A synthetic Blobs dataset is generated using Scikit-learn. The dataset contains 1,200 samples, 8 numerical features, and 7 target classes. The goal is to build, train, and evaluate a neural network that can classify the samples into their corresponding classes.

## Dataset

The dataset is generated using `make_blobs` from Scikit-learn.

- **Number of samples:** 1,200
- **Number of features:** 8
- **Number of classes:** 7
- **Training samples:** 840 (70%)
- **Test samples:** 360 (30%)

The categorical target labels are converted into one-hot encoded representations before training.

## Methodology

The project follows these steps:

1. Generate and explore the synthetic dataset.
2. Visualize the data distribution.
3. Encode the categorical target labels using one-hot encoding.
4. Split the dataset into training and test sets.
5. Scale numerical features using `StandardScaler`.
6. Build a neural network using TensorFlow and Keras.
7. Train the model and evaluate its performance.
8. Compare model performance across different training durations.
9. Visualize training and test loss and accuracy.
10. Examine overfitting and discuss possible prevention techniques.

## Model Architecture

The neural network uses the following architecture:

| Layer | Configuration |
|---|---|
| Input | 8 features |
| Hidden layer | 50 neurons, ReLU |
| Output layer | 7 neurons, Softmax |

**Model configuration:**
- Optimizer: Adam
- Loss function: Categorical Crossentropy
- Evaluation metric: Accuracy
- Total parameters: 807

## Results

After 50 epochs, the model achieved:

- **Test Loss:** 0.8633
- **Test Accuracy:** 69.72%

The experiment was extended to 1,000 epochs to examine the effect of longer training.

The results showed that training loss continued to decrease, while test performance deteriorated. This demonstrated **overfitting**: the model increasingly learned patterns specific to the training data and became less effective at generalizing to unseen data.

## Key Learnings

- Multi-class classification with neural networks
- One-hot encoding of categorical targets
- Feature scaling and data splitting
- Building neural networks with TensorFlow and Keras
- Softmax activation and categorical crossentropy
- Model evaluation using loss and accuracy
- Understanding overfitting through training history plots
- The importance of generalization and validation data

## Technologies Used

- Python
- NumPy
- Matplotlib
- Scikit-learn
- TensorFlow / Keras
- Jupyter Notebook

## Repository Structure

```text
S18D2-S-Data-multiclass-classification/
│
├── multiclass_classification.ipynb
├── README.md
├── Makefile
├── .gitignore
└── tests/
    └── baseline.pickle
```

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/laraolgun74-creator/S18D2-S-Data-multiclass-classification.git
   ```

2. Navigate to the project directory:

   ```bash
   cd S18D2-S-Data-multiclass-classification
   ```

3. Open `multiclass_classification.ipynb` in Jupyter Notebook or Visual Studio Code.

4. Run the notebook cells sequentially.

---

**Project focus:** Exploring neural networks for multi-class classification and understanding the impact of training duration on model generalization.
