# Classifying 102 Flower Species with Neural Networks

CDS6354 group assignment. We classify photos from the Oxford 102 Flower Dataset with Scikit-Learn, and test whether adding hidden layers to a neural network improves the results.

The report and code are both in [CDS6354_Flower_Classification.ipynb](CDS6354_Flower_Classification.ipynb). The assignment brief is in [Description of Assignment.md](Description%20of%20Assignment.md).

**Status:** in progress. The results below are validation scores. The test set has not been used yet.

## Data

We use the [Kaggle version](https://www.kaggle.com/datasets/nunenuh/pytorch-challange-flower-dataset) of the dataset. It is not included in this repository.

The provided test folder has no labels, so we pool the labelled train and validation images, remove 4 duplicates, and split the remaining 7,366 images 70/15/15, stratified by species.

## Results so far

Inputs are 32 × 32 RGB images, flattened to 3,072 values. Macro-F1 is the main metric because the classes are imbalanced.

| Model | Validation macro-F1 | Validation accuracy |
|---|---|---|
| Majority-class baseline | 0.0006 | 3.2% |
| Logistic regression, C=0.001 | 0.221 | 26.7% |
| MLP, 1 hidden layer | 0.242 | 27.3% |
| MLP, 2 hidden layers | 0.261 | 28.7% |
| MLP, 3 hidden layers | 0.263 | 29.0% |
| MLP, 4 hidden layers | 0.248 | 27.9% |
| **RBF SVM, C=10** | **0.306** | **34.5%** |

MLP rows are means of three seeds. Settings were chosen on the validation set, so these scores are slightly optimistic.

A second hidden layer helps a little, and more layers give no clear gain. The networks overfit and do not beat the SVM. One likely reason is that flattened pixels discard spatial structure.

## Run it

The notebook was run with Python 3.12.4 and the package versions below.

1. Install the packages:

   ```
   pip install numpy==2.2.6 pandas==2.3.3 matplotlib==3.10.8 pillow==11.2.1 scikit-learn==1.8.0 notebook==7.6.5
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

Nilsback, M-E. and Zisserman, A. (2008). Automated Flower Classification over a Large Number of Classes. *Proceedings of the Indian Conference on Computer Vision, Graphics and Image Processing*.
