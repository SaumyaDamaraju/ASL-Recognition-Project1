# ASL Sign Recognition

## Overview
This project uses a Convolutional Neural Network (CNN) to recognize American Sign Language (ASL) alphabet hand gestures from images.

## Technologies
- Python
- TensorFlow and Keras
- Google Colab
- NumPy
- Matplotlib

## Dataset
The model is trained using the ASL Alphabet dataset, containing 87,000 training images across 29 classes (A–Z, space, delete, and nothing).

## How It Works
1. Images are resized to 64 × 64 pixels.
2. A CNN extracts visual features from the hand gestures.
3. The model predicts the most likely class.
4. The predicted letter is displayed.

