# Pneumonia Chest X-Ray Classifier

A deep learning model for classifying chest X-ray images to detect pneumonia.
**The model is still in progress, I'm still working on it. View the next steps at the bottom**


## Setup Instructions

This project uses chest X-ray images from the Kaggle dataset [Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/paultimothymooney/chest-xray-pneumonia).

### Prerequisites

- Python 3.6+
- pip (Python package manager)

### Installation

1. Clone this repository:
   ```
   git clone https://github.com/yourusername/pneumonia-classifier.git
   cd pneumonia-classifier
   ```

2. Make the setup script executable:
   ```
   #run this in the terminal
   chmod +x setup.sh
   ```

3. Run the setup script:
   ```
   ./setup.sh
   ```

The setup script will:
- Install all required Python dependencies from requirements.txt
- Download the chest X-ray pneumonia dataset
- Extract the dataset to the `data` directory
- Clean up temporary files

## Dataset

**Chest X-Ray Images (Pneumonia)** by Paul Mooney, on Kaggle:
https://www.kaggle.com/paultimothymooney/chest-xray-pneumonia

- Kaggle ID: `paultimothymooney/chest-xray-pneumonia`
- Size: ~1.2 GB extracted, 5,856 JPEGs. Not in git (`data/` is ignored).
- Get it: run `./setup.sh`, or `kaggle datasets download paultimothymooney/chest-xray-pneumonia` and unzip into `data/`

| Split | NORMAL | PNEUMONIA |
|---|---|---|
| `data/train` | 1,341 | 3,875 |
| `data/val` | 8 | 8 |
| `data/test` | 234 | 390 |

The trained model (`best_model.h5`, 148 MB) isn't in git either: over GitHub's file limit. Re-run `notebook.ipynb` to recreate it.

## Model Training

[Instructions for model training will be added here]

## Next steps
- Implement regularization techniques (e.g Dropout layer) to decrease high variance
- Evaluate the model using test_generator

