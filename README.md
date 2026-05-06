# GTZAN Music Genre Classification

A machine learning project for classifying music genres using the GTZAN dataset.

## Project Structure

- `01_EDA_GTZAN.ipynb` - Exploratory data analysis and data preparation
- `02_Preprocessing_GTZAN.ipynb` - Feature extraction and preprocessing
- `03_Modelling_Evaluation_GTZAN.ipynb` - Model training and evaluation

## Data

- GTZAN dataset with 10 music genres
- Audio files located in `data/raw/gtzan_wav/Data/genres_original/`
- Pre-computed features in `data/raw/gtzan_wav/Data/features_3_sec.csv` and `features_30_sec.csv`

## Usage

1. Install dependencies: `pip install -r requirements.txt`
2. Open notebooks in Jupyter and run cells sequentially

## Notebooks

1. **EDA** - Load and explore the dataset
2. **Preprocessing** - Extract audio features (MFCC, spectral, etc.)
3. **Modelling** - Train classifiers (SVM, Random Forest, CNN) and evaluate