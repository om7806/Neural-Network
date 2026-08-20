# Neural Network From Scratch — Wine Quality

Binary classification of red-wine quality using a feedforward neural network implemented manually with NumPy.

## Dataset
UCI Wine Quality: https://archive.ics.uci.edu/dataset/186/wine+quality

Red wine: 1,599 samples, 11 physicochemical input features.  
Target: `0 = quality < 7`, `1 = quality >= 7`.

## Architecture
11 inputs → 16 ReLU → 8 ReLU → 1 Sigmoid

## Methods
- Binary Cross-Entropy
- Batch Gradient Descent
- Forward Propagation
- Backpropagation
- Loss/accuracy visualization
- Confusion matrix

## Requirements
```bash
pip install numpy pandas matplotlib
```

Open `Bhushan_Bhamare_WineQuality_NeuralNetwork_Assignment.ipynb` in Jupyter or Google Colab and run all cells.
