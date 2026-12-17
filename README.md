# Deep-learning: four-class object classification

Classify a photo as `bag`, `cups`, `plastic_bottle` or `sneaker`.

**Labelling rule:** a glass or cup used for drinking belongs to `cups`, even if it has a label.

## Data

| Split | Images | Source |
|---|---|---|
| train | 192 | [Open Images V7](https://storage.googleapis.com/openimages/web/download_v7.html), object crops filtered by hand |
| validation | 47 | same as train |
| test | 160 (40 per class) | my own phone photos |

Phone photos are used only in `test`. For Open Images, at most one crop was taken from each source image within a class, and a perceptual hash check found no near-identical images across splits. This check cannot detect the same object photographed from a different angle.

## Setup and run

The [notebook](Final_Project_Option_A.ipynb) was written for Google Colab. To try the best model, open it in [Colab](https://colab.research.google.com/github/aset666/Deep-learning/blob/main/Final_Project_Option_A.ipynb), run the **last cell** and upload a photo.

To install the environment locally (Python 3.13, CPU):

```bash
git clone https://github.com/aset666/Deep-learning.git
cd Deep-learning
pip install -r requirements.txt --extra-index-url https://download.pytorch.org/whl/cpu
```

The training cells use Colab paths (`/content`, Google Drive), so they need path changes to run locally.

## Test results

| Model | Seed | Accuracy | Macro-F1 | Predictions | Weights |
|---|---|---|---|---|---|
| CNN from scratch | 42 | 25.0% | 0.108 | [csv](cnn_seed42_test_predictions.csv) | [pth](cnn_best_seed42.pth) |
| CNN from scratch | 123 | 25.0% | 0.107 | [csv](cnn_seed123_test_predictions.csv) | [pth](cnn_best_seed123.pth) |
| CNN from scratch | 777 | 25.0% | 0.101 | [csv](cnn_seed777_test_predictions.csv) | [pth](cnn_best_seed777.pth) |
| MobileNetV3 Small, frozen | not recorded | 82.5% | 0.826 | [csv](frozen_mobilenet_test_predictions%20%281%29.csv) | [pth](mobilenet_v3_small_4classes.pth) |
| MobileNetV3 Small, fine-tuned | 42 | 87.5% | 0.874 | [csv](finetuned_seed42_test_predictions.csv) | [pth](finetuned_best_seed42.pth) |
| MobileNetV3 Small, fine-tuned | 123 | 85.0% | 0.848 | [csv](finetuned_seed123_test_predictions.csv) | [pth](finetuned_best_seed123.pth) |
| **MobileNetV3 Small, fine-tuned** | **777** | **88.1%** | **0.877** | [csv](finetuned_seed777_test_predictions.csv) | [pth](finetuned_best_seed777.pth) |

Seed 777 was selected by validation macro-F1 (0.917). The CNN reaches only chance-level accuracy on the phone photos.

[Experiment log](experiment_log.csv) · [Error analysis](finetuned_seed777_error_analysis.csv) · [Loss curves](main_models_loss_curves.png)
