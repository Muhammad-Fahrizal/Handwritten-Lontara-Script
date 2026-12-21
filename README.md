# Handwritten Aksara Lontara Recognition: ResNet Depth & Resolution Ablation Study

An empirical ablation study evaluating the impact of network depth (**ResNet-18, ResNet-34, ResNet-50, ResNet-101, and ResNet-152**) and input image resolution (**128×128 vs. 64×64**) on handwritten **Aksara Lontara** character recognition using Keras.

## Dataset
The full handwritten Aksara Lontara image dataset (~50 MB zipped) is hosted on Kaggle:
* **Kaggle Dataset:** [Handwritten Lontara Script on Kaggle](https://www.kaggle.com/datasets/fahrizalmuh/handwritten-lontara-script)
* **Classes:** 23 Aksara Lontara characters
* **Split:** 11,178 total images (7,452 training / 3,726 validation)

### Quick Download via Kaggle API
```bash
# Install Kaggle CLI
pip install kaggle

# Download and extract the dataset into ./data
kaggle datasets download -d fahrizalmuh/handwritten-lontara-script -p ./data --unzip
```

## Ablation Study Results

All models were trained for up to 20 epochs with early stopping (`patience = 4`, `seed = 0`).

### 1. Network Depth Comparison (`128 × 128` Input Resolution)

| Model | Parameters | Best Epoch | Val Accuracy | Val Loss | Macro F1 | Macro AUC | Train Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **ResNet-18** | 11.19M | 6 / 10 | 94.95% | 0.1510 | 0.9480 | 0.9996 | 2.9 min |
| **ResNet-34** | 21.31M | 7 / 11 | **95.95%** | **0.1346** | **0.9577** | **0.9997** | 3.5 min |
| **ResNet-50** | 23.60M | 9 / 13 | 94.93% | 0.2081 | 0.9492 | 0.9989 | 8.1 min |
| **ResNet-101** | 42.65M | 11 / 15 | 95.06% | 0.2304 | 0.9485 | 0.9990 | 13.8 min |
| **ResNet-152** | 58.34M | 8 / 12 | 94.58% | 0.2475 | 0.9418 | 0.9987 | 16.3 min |

### 2. Image Resolution Comparison (`64 × 64` Input Resolution)

| Model | Parameters | Best Epoch | Val Accuracy | Val Loss | Macro F1 | Macro AUC | Train Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **ResNet-34 (64×64)** | 21.31M | 8 / 12 | 92.65% | 0.2910 | 0.9240 | 0.9988 | 2.5 min |
| **ResNet-152 (64×64)** | 58.34M | 7 / 11 | 81.64% | 1.2565 | 0.8064 | 0.9859 | 7.9 min |

## Key Findings
* **Optimal Architecture (`ResNet-34` at `128×128`):** Achieved the highest validation accuracy (**95.95%**), lowest validation loss (**0.1346**), and best Macro F1 (**0.9577**) while training in just **3.5 minutes**—nearly 5× faster than ResNet-152.
* **Diminishing Returns with Depth:** Scaling past 34 layers (`ResNet-50` through `ResNet-152`) did not improve accuracy and increased validation loss (from `0.1346` to `0.2475`), indicating that shallower residual blocks capture the stroke geometry of handwritten Lontara characters without over-parameterization.
* **Sensitivity to Input Resolution:** Downsampling inputs to `64×64` degraded performance across all tested depths, particularly in deeper networks where spatial downsampling layers caused `ResNet-152` accuracy to drop from **94.58%** to **81.64%**.

## Setup & Usage
1. Clone this repository:
   ```bash
   git clone https://github.com[your-github-username]/[your-repo-name].git
   cd [your-repo-name]
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Download the dataset via the Kaggle API command above and run the Jupyter notebooks in `notebooks/` to reproduce the experiments and model weights.
