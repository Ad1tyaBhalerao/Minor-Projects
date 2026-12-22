
# CIFAR-10 Image Classification using PyTorch

## Overview

This project implements a Convolutional Neural Network (CNN) using PyTorch to classify images from the CIFAR-10 dataset into 10 different categories.

The model is trained and validated using the CIFAR-10 training dataset and evaluated on the separate test dataset.

**Achieved Test Accuracy: 74.38%**

## Dataset

The project uses the original CIFAR-10 dataset through `torchvision.datasets.CIFAR10`.

CIFAR-10 contains 60,000 colour images belonging to 10 classes:

- Airplane
- Automobile
- Bird
- Cat
- Deer
- Dog
- Frog
- Horse
- Ship
- Truck

**Dataset Details:**
- Total images: 60,000
- Training images: 40,000
- Validation images: 10,000
- Testing images: 10,000
- Image dimensions: 32 × 32 × 3
- Number of classes: 10

The original training dataset of 50,000 images was divided into training and validation subsets.

## Model Architecture

A Convolutional Neural Network (CNN) consisting of three convolutional layers followed by fully connected layers.

### Convolutional Layers

| Layer | Configuration |
|---|---|
| Conv2D 1 | 3 → 32 channels, 3×3 kernel |
| ReLU | Activation function |
| MaxPool2D | 2×2 |
| Conv2D 2 | 32 → 64 channels, 3×3 kernel |
| ReLU | Activation function |
| MaxPool2D | 2×2 |
| Conv2D 3 | 64 → 128 channels, 3×3 kernel |
| ReLU | Activation function |
| MaxPool2D | 2×2 |

### Fully Connected Layers

```text
Flatten (2048 features)
       ↓
Linear (2048 → 256)
       ↓
ReLU
       ↓
Dropout (0.3)
       ↓
Linear (256 → 10)
```

The final layer produces scores for the 10 CIFAR-10 classes.

## Data Preprocessing

The following preprocessing techniques were applied:

- Min-Max Scaling of image pixel values.
- Normalization using `transforms.Normalize()`.
- No data augmentation was applied.

## Training Configuration

| Parameter | Value |
|---|---|
| Framework | PyTorch |
| Loss Function | CrossEntropyLoss |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Weight Decay | 0.0001 |
| Batch Size | 128 |
| Epochs | 10 |
| Training Device | NVIDIA RTX 4050 Laptop GPU |
| Checkpoint Selection | Lowest Validation Loss |

Training and validation losses were monitored throughout the training process.

## Results

**Test Accuracy: 74.38%**

A Training Loss vs Validation Loss graph is included in the notebook to visualize the model's learning behaviour.

The model parameters were saved in:

`best_learnable_params.pt`

The checkpoint corresponds to the epoch with the lowest validation loss.

## Project Structure

```text
CIFAR10-Image-Classification-PyTorch/
│
├── main.ipynb
├── best_learnable_params.pt
├── requirements.txt
└── README.md
```

## Technologies Used

- Python 3.13.9
- PyTorch 2.16.0
- Torchvision
- Matplotlib
- CUDA 13.4
- Jupyter Notebook

## Installation

Clone the repository:

```bash
git clone <repository-url>
cd CIFAR10-Image-Classification-PyTorch
```

Install dependencies:

```bash
pip install -r requirements.txt
```

For GPU support, install a PyTorch build compatible with your CUDA environment.

Refer to the official installation guide:

https://pytorch.org/get-started/locally/

## Running the Project

1. Clone the repository.
2. Install the required dependencies.
3. Open the Jupyter Notebook.
4. Execute the notebook cells sequentially.

**Note:** The notebook uses `download=False` because the CIFAR-10 dataset was already available locally during development.

If the dataset is not available locally, change `download=False` to `download=True` when loading the dataset.

## Future Improvements

- Experiment with data augmentation techniques.
- Compare different CNN architectures.
- Experiment with different regularization techniques.
- Improve classification accuracy through hyperparameter tuning.
- Add confusion matrix and per-class evaluation metrics.
- Develop an interface for classifying user-provided images.

## Author

**Aditya Bhalerao**
