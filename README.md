# CNN-Cards: Card Classification

This repository contains a Deep Learning project focused on classifying different types of playing cards using Convolutional Neural Networks (CNNs). The project explores various model architectures, fine-tuning techniques, and data augmentation strategies to achieve highly accurate predictions.

## Project Overview

The main objective of this project is to build a robust image classification model capable of distinguishing between 53 different card classes. Throughout the project, several CNN architectures combined with custom dense layers were experimented with, leading to progressive improvements in model performance.

### Key Experiments & Techniques

1. **Initial Architecture Exploration**: 
   - Experimented with different dense layers to improve predictive capacity.
   - Replaced standard flattening with `GlobalAveragePooling2D` to drastically reduce the number of parameters, improving generalization and computational efficiency while reducing the risk of overfitting.

2. **MobileNetV2 & Fine-Tuning**:
   - Explored transfer learning with **MobileNetV2** as the base model.
   - Progressively unfroze layers for fine-tuning, achieving an initial accuracy of ~93%.
   - Implemented regularization techniques (Dropout and L2) to reach **97% accuracy** on the test set.

3. **Data Augmentation**:
   - Applied advanced transformations to increase the variability and complexity of the training data.
   - **Manual Augmentation**: Addressed class imbalance by manually generating new images for the worst-performing classes using Canva. This significantly improved the model's ability to generalize on difficult classes.

4. **ResNet50**:
   - Transitioned to the **ResNet50** architecture.
   - Combined with manual data augmentation, refined dense layers, and strategic unfreezing of CNN layers, this approach yielded a **98.57% accuracy**.

5. **EfficientNetV2 (Final Model)**:
   - To maximize performance, **EfficientNetV2** was used as the final architecture.
   - Backed by optimized data augmentation and fine-tuning, this model reached **99.25% accuracy** on the test set and **100% validation accuracy** during training.
   - In the ultimate evaluation, the model achieved an outstanding **99.6% accuracy** and a **100% macro average**, failing on only a single prediction.

## Repository Structure

- `Class_Cards_Santiago_López.ipynb`: The main Jupyter Notebook contains the implementation, training processes (including the "Fine Tuning Train" section), and evaluation of the models.
- `Datasets/`: Directory intended for storing the training, validation, and test datasets.
- `Models/`: Directory containing saved models (e.g., `.h5` files) from various experiments.

## Getting Started

To run the notebook and reproduce the results:

1. Clone this repository.
2. Ensure you have the required dependencies installed:
   ```bash
   pip install tensorflow keras keras-hub matplotlib pandas numpy
   ```
3. Open `Class_Cards_Santiago_López.ipynb` in Jupyter Notebook or Google Colab.
4. Ensure the dataset paths are correctly configured for your local environment or Google Drive if using Colab.

## Author
Santiago López Sánchez
