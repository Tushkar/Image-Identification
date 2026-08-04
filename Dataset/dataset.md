# Dataset Structure

The dataset should be organized in the following directory structure before running the notebook.

```
data/
│
├── train/
│   ├── class_1/
│   │   ├── img1.jpg
│   │   ├── img2.jpg
│   │   └── ...
│   │
│   ├── class_2/
│   │   ├── img1.jpg
│   │   ├── img2.jpg
│   │   └── ...
│   │
│   └── ...
│
├── val/
│   ├── class_1/
|   |   ├── img1.jpg
│   │   ├── img2.jpg
│   │   └── ...
│   ├── class_2/
|   |   ├── img1.jpg
│   │   ├── img2.jpg
│   │   └── ...
│   └── ...
│
└── test/
|   ├── class_1/
|   |   ├── img1.jpg
│   │   ├── img2.jpg
│   │   └── ...
|   ├── class_2/
|   |   ├── img1.jpg
│   │   ├── img2.jpg
│   │   └── ...
    └── ...
```

## Folder Description

- **train/** – Images used to train the deep learning model.
- **val/** – Images used for validation during training.
- **test/** – Images used for final model evaluation.
- **class_1, class_2, ...** – Each folder represents a unique image category.

## Example

```text
data/
│
├── train/
│   ├── cat/
│   ├── dog/
│   └── horse/
│
├── val/
│   ├── cat/
│   ├── dog/
│   └── horse/
│
└── test/
    ├── cat/
    ├── dog/
    └── horse/
```

 **Recommended Split:**

 - **Option 1 (Preferred):** **80% Training • 10% Validation • 10% Testing**
 - **Option 2:** **70% Training • 15% Validation • 15% Testing**

 Both dataset splits are widely used in deep learning. The **80/10/10** split is generally preferred for larger datasets such as ImageNet, while the **70/15/15** split provides a larger validation and testing set for more robust model evaluation.

 