# Classifying 102 Flower Species with Neural Networks

CDS6354 group assignment. We classify photos from the Oxford 102 Flower Dataset with Scikit-Learn, and test whether adding hidden layers to a neural network improves the results.

The report and code are both in [CDS6354_Flower_Classification.ipynb](CDS6354_Flower_Classification.ipynb). The assignment brief is in [Description of Assignment.md](Description%20of%20Assignment.md).

**Status:** in progress. The notebook report and the [poster](Poster.pdf) are written. Group details on the poster are still placeholders.

## Data

We use the [Kaggle version](https://www.kaggle.com/datasets/nunenuh/pytorch-challange-flower-dataset) of the dataset. It is not included in this repository.

The provided test folder has no labels, so we pool the labelled train and validation images, remove 4 duplicates, and split the remaining 7,366 images 70/15/15, stratified by species.

## Final test

The chosen model is the MLP with one hidden layer on colour + shape features. On the held-out test set (1,105 photos, used once) it scores **0.625 macro-F1 and 64.2% accuracy**, the mean of three seeds. Validation gave 0.616 and 64.1%.

## Validation results

Macro-F1 is the main metric because the classes are imbalanced. Two kinds of input were tried:

- **Raw pixels:** 32 × 32 RGB images, flattened to 3,072 values.
- **Colour + shape:** HSV colour histograms and HOG (edge directions), 708 values.

| Model | Raw pixels: macro-F1 (accuracy) | Colour + shape: macro-F1 (accuracy) |
|---|---|---|
| Majority-class baseline | 0.0006 (3.2%) | – |
| Logistic regression | 0.221 (26.7%) | 0.606 (62.9%) |
| RBF SVM, C=10 | 0.306 (34.5%) | **0.616** (63.3%) |
| MLP, 1 hidden layer | 0.242 (27.3%) | **0.616 (64.1%)** |
| MLP, 2 hidden layers | 0.261 (28.7%) | 0.592 (62.0%) |
| MLP, 3 hidden layers | 0.263 (29.0%) | 0.559 (59.2%) |
| MLP, 4 hidden layers | 0.248 (27.9%) | 0.537 (57.2%) |

MLP rows are means of three seeds. Logistic regression uses its best `C` for each input. Settings were chosen on the validation set, so these scores are slightly optimistic.

Better inputs help far more than more layers: macro-F1 doubles. On the better inputs, extra layers make the network worse.

## Run it

The notebook was run with Python 3.12.4 and the package versions below.

1. Install the packages:

   ```
   pip install numpy==2.2.6 pandas==2.3.3 matplotlib==3.10.8 pillow==11.2.1 scikit-learn==1.8.0 scikit-image==0.26.0 notebook==7.6.5
   ```

2. Download the dataset from Kaggle and extract it so that the folders look like this:

   ```
   data/
   ├── cat_to_name.json
   └── dataset/
       ├── train/
       └── valid/
   ```

   If your data is elsewhere, change `DATA_DIR` in Section 3.1 of the notebook.

3. Start Jupyter from this folder and run all cells:

   ```
   jupyter notebook CDS6354_Flower_Classification.ipynb
   ```

## Reference

Nilsback, M-E. and Zisserman, A. (2008). Automated flower classification over a large number of classes. *Sixth Indian Conference on Computer Vision, Graphics & Image Processing (ICVGIP)*, pp. 722–729. https://doi.org/10.1109/ICVGIP.2008.47

Full references are in Section 10 of the notebook.
