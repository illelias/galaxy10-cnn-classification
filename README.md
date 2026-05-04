# Galaxy10 CNN Morphology Classification

## Overview

This project focuses on **galaxy morphology classification** using the Galaxy10 dataset. The goal is to automatically classify galaxy images into ten distinct morphological categories using deep learning techniques.

A custom **Convolutional Neural Network (CNN)** was designed, trained, and evaluated, achieving strong performance despite challenges such as class imbalance and visually similar categories.

---

## Dataset

The project uses the **Galaxy10 DECals dataset**, which contains ~17,000+ labeled galaxy images across 10 classes:

* Disturbed Galaxies
* Merging Galaxies
* Round Smooth Galaxies
* In-between Round Smooth Galaxies
* Cigar Shaped Smooth Galaxies
* Barred Spiral Galaxies
* Unbarred Tight Spiral Galaxies
* Unbarred Loose Spiral Galaxies
* Edge-on Galaxies without Bulge
* Edge-on Galaxies with Bulge

---

## Methodology

### Model Architecture

A custom CNN was implemented with the following components:

* Multiple convolutional layers with **Batch Normalization**
* **Max Pooling** for spatial downsampling
* **Dropout layers** to reduce overfitting
* **Global Average Pooling** for improved generalization
* Fully connected dense layers with softmax output

### Training Setup

* Loss Function: Categorical Crossentropy
* Optimizer: Adam
* Batch Size: 32
* Data Split: 70% train / 15% validation / 15% test
* Callbacks:

  * Early Stopping
  * Reduce Learning Rate on Plateau
  * Model Checkpointing

### Data Augmentation

* Random horizontal flips
* Small rotations
* Minor zoom transformations

---

## Results

* **Test Accuracy:** ~87%
* **Test Loss:** ~0.35

The CNN model outperformed alternative approaches (e.g., transfer learning baseline and Siamese network + KNN), demonstrating strong capability in extracting spatial features from galaxy images.

---

## Challenges

* **Class Imbalance:** Some classes had significantly fewer samples
* **Visual Similarity:** Certain galaxy types (e.g., spiral subclasses) are difficult to distinguish
* **Overfitting Risk:** Addressed using dropout and data augmentation

---

## Future Work

* Apply **class balancing techniques** (e.g., weighted loss or oversampling)
* Explore **attention mechanisms** or more advanced architectures
* Improve performance on minority classes
* Test additional transfer learning models

---

## Repository Structure

```
├── data/                # Dataset (not included or linked)
├── notebooks/           # Jupyter/Colab notebooks
├── models/              # Saved models
├── results/             # Figures, plots, evaluation outputs
├── src/                 # Training and preprocessing scripts
└── README.md
```

---

## How to Run

1. Clone the repository:

```
git clone https://github.com/yourusername/galaxy10-cnn-morphology-classification.git
```

2. Install dependencies:

```
pip install -r requirements.txt
```

3. Run training:

```
python train.py
```

---

## Technologies Used

* Python
* TensorFlow / Keras
* NumPy, Pandas
* Matplotlib

---

## Author

Elias Illescas
M.S. Data Science – St. John’s University

---

## License

This project is for academic and research purposes.
