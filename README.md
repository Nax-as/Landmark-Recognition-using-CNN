readme = """# Landmark Recognition using CNN

## Project Overview
This project implements a Convolutional Neural Network (CNN) to recognize and classify landmarks from Google Street View images. The model is trained on a subset of the Google Landmark Recognition 2021 dataset.

## Dataset
- Source: Google Landmark Recognition 2021 (Kaggle Competition)
- Total images used: 593
- Number of classes: 44
- Image size: 128x128 pixels

## Preprocessing Steps
1. Filtered landmark classes (IDs 1-500)
2. Undersampling: max 80 images per class
3. Image resizing to 128x128
4. Pixel normalization (0-255 to 0-1)
5. Label Encoding for non-contiguous class IDs
6. Train/Val/Test split: 85% / 10% / 5%
7. Oversampling of minority classes

## Methodology
- Deep Learning approach using CNN
- 5 Convolutional blocks (32, 64, 128, 256, 512 filters)
- Each block: Conv2D + BatchNormalization + MaxPooling
- Classification head: Flatten + Dense(512) + Dropout(0.5) + Softmax
- Total parameters: ~5.8 million

## Data Augmentation
- Random Zoom
- Random Contrast
- Random Translation
- Random Rotation

## Training Configuration
- Optimizer: SGD (learning_rate=0.01, momentum=0.9)
- Loss: Sparse Categorical Crossentropy
- Batch size: 64
- Max epochs: 1000 (with early stopping)
- Callbacks: EarlyStopping, ReduceLROnPlateau, ModelCheckpoint

## Results
- Training Accuracy: ~96%
- Validation Accuracy: ~51%
- Test Accuracy: 62.96% (17/27)
- Training Duration: ~2 minutes

## Challenges Faced
- Full dataset is 100GB — used subset of 593 images across 44 classes
- Class imbalance addressed using oversampling and class weights
- Overfitting observed due to limited training data

## Potential Improvements
- Use pretrained models (EfficientNet, ResNet) for transfer learning
- Download more training images for better generalization
- Apply stronger regularization techniques
- Use larger image size (224x224)

## Steps to Run
1. Install dependencies: tensorflow, opencv-python, scikit-learn, pandas, numpy
2. Download dataset from Kaggle: landmark-recognition-2021
3. Run the notebook cells in order
4. Model trains automatically with early stopping

## Requirements
- Python 3.x
- TensorFlow 2.x
- OpenCV
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
