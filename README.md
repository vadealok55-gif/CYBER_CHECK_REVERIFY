# CYBER_CHECK_REVERIFY

## Project Overview

This repository appears to be a phishing detection project centered on URL classification and model artifacts. It includes:

- `DatasetsParts/` — a dataset archive split into multiple ZIP parts and a SQL dump describing URL records.
- `phishing_model/` — saved machine learning model files and preprocessing artifacts.

The repository does not currently contain training or inference source code, so this README focuses on how to arrange the dataset and how to use the saved models.

## Repository Structure

```text
CYBER_CHECK_REVERIFY/
├── DatasetsParts/
│   ├── index.sql
│   └── dataset/
│       ├── dataset_part_1.zip
│       ├── dataset_part_2.zip
│       ├── dataset_part_3.zip
│       ├── dataset_part_4.zip
│       ├── dataset_part_5.zip
│       ├── dataset_part_6.zip
│       ├── dataset_part_7.zip
│       └── dataset_part_8.zip
└── phishing_model/
    ├── gru_phishing_model.h5
    ├── lstm_phishing_model.h5
    ├── phishing_url_detector_rf.pkl
    ├── scaler.pkl
    └── tfidf_vectorizer.pkl
```

## Dataset Arrangement

The dataset is split into eight ZIP archives inside `DatasetsParts/dataset/`.

Each ZIP file contains a directory of `.html` files representing URL records. For example, `dataset_part_1.zip` contains a directory named `dataset-part-1/` with URL HTML content files.

### To prepare the dataset:

1. Create a folder for extraction, for example `data/`.
2. Extract all ZIP archives from `DatasetsParts/dataset/` into that folder.

Example extraction using Python:

```python
import zipfile
import pathlib

root = pathlib.Path('DatasetsParts/dataset')
target = pathlib.Path('data')
target.mkdir(exist_ok=True)

for zip_path in sorted(root.glob('dataset_part_*.zip')):
    with zipfile.ZipFile(zip_path, 'r') as z:
        z.extractall(target)
        print(f'Extracted {zip_path} -> {target}')
```

After extraction, you should have directories such as `data/dataset-part-1/`, `data/dataset-part-2/`, etc.

## SQL Data Reference

The file `DatasetsParts/index.sql` contains a MySQL dump for a database named `db_dlmretrain` and a table named `index`.

Table columns:

- `rec_id` — record ID
- `url` — the URL string
- `website` — a website identifier or filename
- `result` — label value, likely `1` for phishing and `0` for legitimate
- `created_date` — timestamp when the record was created

This SQL file is useful for understanding the label mapping and building a dataset index or database replica.

## Kaggle Dataset References

The dataset in this repository appears to be a phishing URL classification dataset. These Kaggle links provide similar phishing URL or website datasets that can be used for comparison, expansion, or replacement if needed.

- [Phishing Site URLs](https://www.kaggle.com/datasets/taruntiwarihp/phishing-site-urls)
- [Phishing URL detection dataset](https://www.kaggle.com/datasets/hasibur013/phishing-data)
- [Phishing Url](https://www.kaggle.com/datasets/hemanthpingali/phishing-url)
- [Phishing and Legitimate URLS](https://www.kaggle.com/datasets/harisudhan411/phishing-and-legitimate-urls)
- [Real-World Phishing URL Classification Data](https://www.kaggle.com/datasets/dhrubangtalukdar/real-world-phishing-url-classification-data)

## Model Artifacts

The saved model files are located in `phishing_model/`:

- `gru_phishing_model.h5` — Keras model file for a GRU-based phishing detector
- `lstm_phishing_model.h5` — Keras model file for an LSTM-based phishing detector
- `phishing_url_detector_rf.pkl` — pickled random forest model or another scikit-learn model
- `scaler.pkl` — pickled scaler for feature normalization
- `tfidf_vectorizer.pkl` — pickled TF-IDF vectorizer for transforming text/URL data

## Requirements

The exact dependencies are not included, but the models suggest the following Python packages:

- `tensorflow` or `keras` for `.h5` models
- `scikit-learn` for `.pkl` model, scaler, and vectorizer
- `numpy`
- `pandas` if you process tabular data

You can install them via pip:

```bash
pip install numpy pandas scikit-learn tensorflow
```

If your environment uses `keras` separately, install that package too.

## Example Usage

Below are example snippets to load the saved artifacts and run basic inference.

### Load Keras models

```python
from tensorflow.keras.models import load_model

gru_model = load_model('phishing_model/gru_phishing_model.h5')
lstm_model = load_model('phishing_model/lstm_phishing_model.h5')
```

### Load scikit-learn artifacts

```python
import pickle

with open('phishing_model/tfidf_vectorizer.pkl', 'rb') as f:
    tfidf = pickle.load(f)

with open('phishing_model/scaler.pkl', 'rb') as f:
    scaler = pickle.load(f)

with open('phishing_model/phishing_url_detector_rf.pkl', 'rb') as f:
    rf_model = pickle.load(f)
```

### Preprocess and predict

```python
url = 'http://example.com/phishing'

# transform text-based features
x_text = tfidf.transform([url])

# if the classifier expects scaled features, apply scaler
# x_scaled = scaler.transform(x_text.toarray())

prediction = rf_model.predict(x_text.toarray())
print('prediction', prediction)
```

> Note: The exact preprocessing pipeline is not available in this repository, so you may need to adapt feature extraction to match the saved model inputs.

## Running the Project

As-is, this repository does not include an entrypoint or runnable script. To run the project, you must:

1. Extract the dataset archives from `DatasetsParts/dataset/`.
2. Install Python dependencies.
3. Create a small Python script for preprocessing and inference.
4. Load the saved model files from `phishing_model/`.

### Suggested workflow

1. Extract dataset files.
2. Build a dataset index from `DatasetsParts/index.sql` or by mapping extracted files to labels.
3. Load and preprocess URL text using `tfidf_vectorizer.pkl` and optionally `scaler.pkl`.
4. Run inference with `phishing_url_detector_rf.pkl` or the `.h5` sequence models.

## Notes and Caveats

- There is no training code provided, so retraining the models from scratch is not possible without additional source files.
- The repository does not include a documented API or command-line interface.
- The `.h5` files may require TensorFlow 2.x compatibility.
- The `.pkl` files likely require the same scikit-learn version used when they were saved.

## Recommended Next Step

If you want to use this project immediately, add a script named `run_inference.py` or `predict.py` that:

1. loads `tfidf_vectorizer.pkl`
2. loads `phishing_url_detector_rf.pkl` or one of the `.h5` models
3. preprocesses test URLs
4. prints predictions

If you want, I can also generate a starter Python inference script for this repository.
