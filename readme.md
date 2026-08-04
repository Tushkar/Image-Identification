# Image Classification using ResNet18

Fine-tunes an ImageNet-pretrained **ResNet18** on a custom image classification dataset and evaluates the model using accuracy, a confusion matrix, and a classification report.

---

## Project Structure

```text
project/
│
├── train_imagenet_model.ipynb
├── README.md
│
└── data/
    ├── train/
    │   ├── class_1/
    │   ├── class_2/
    │   └── ...
    ├── val/
    │   ├── class_1/
    │   ├── class_2/
    │   └── ...
    └── test/
        ├── class_1/
        ├── class_2/
        └── ...
```

Each class folder contains the corresponding images (`.jpg`, `.png`, etc.).

**Recommended dataset split**

- **80%** Training / **10%** Validation / **10%** Testing 
OR
- **70%** Training / **15%** Validation / **15%** Testing

---

## Requirements

- Python 3.9+
- PyTorch
- TorchVision
- NumPy
- Matplotlib
- scikit-learn
- Jupyter Notebook

Install all dependencies:

```bash
pip install torch torchvision numpy matplotlib scikit-learn jupyter
```

---

## Usage

1. Place the dataset inside the `data/` directory.
2. Open `train_imagenet_model.ipynb`.
3. Set the dataset path if required.
4. Run all notebook cells.

The notebook will:

- Load the dataset
- Fine-tune a ResNet18 model
- Save the best model (`best_model.pth`)
- Plot training metrics
- Evaluate on the test set
- Display a confusion matrix and classification report

---

## Output

- `best_model.pth`
- Training & validation curves
- Test accuracy
- Confusion matrix
- Classification report

---

## Notes

- Easily switch to **ResNet34**, **ResNet50**, or other torchvision models.
- GPU acceleration is automatically used when available.