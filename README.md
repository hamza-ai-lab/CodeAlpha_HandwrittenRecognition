# # Handwritten Digit Recognition (MNIST)

CodeAlpha Machine Learning Internship, Task 3.

## Objective
Recognize handwritten digits (0 to 9) from images using a Convolutional Neural Network (CNN).

## Dataset
MNIST dataset, loaded through Keras. 60,000 training images and 10,000 test images, each 28x28 grayscale.

## Approach
- Pixel values scaled from 0-255 to 0-1 and images reshaped to 28x28x1
- CNN architecture: 2 Conv2D layers with MaxPooling, Flatten, Dropout, Dense (128), Softmax output (10 classes)
- Trained for 8 epochs with the Adam optimizer
- Evaluation: test accuracy, accuracy/loss curves, confusion matrix, classification report, wrong predictions

## Results
The model reached about 99% accuracy on the test set. Misclassified digits are mostly unclearly written ones.

## Tools
Python, TensorFlow/Keras, NumPy, Matplotlib, Seaborn, Scikit-learn

## Author
Hamza Imran
