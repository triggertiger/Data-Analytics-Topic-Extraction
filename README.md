## Ticket-Support – Topic Extraction

This repository explores topic extraction on a customer-support ticket dataset using three different NLP pipelines.
All experiments are implemented in Jupyter Notebooks due to the exploratory and iterative nature of the work.

### Project Overview

The goal of this project is to compare three common approaches for unsupervised topic modeling:

1. CountVectorizer + Latent Dirichlet Allocation (LDA)

2. TF-IDF + Non-Negative Matrix Factorization (NMF)

3. Word2Vec embeddings + KMeans clustering

### Dataset

Dataset: Customer Support Ticket Dataset, available [in this link](https://www.kaggle.com/datasets/suraj520/customer-support-ticket-dataset).

The notebooks automatically download and place the dataset into the local ./data directory on first run.

### Installation

All dependencies are listed in requirements.txt.

```bash
pip install -r requirements.txt
```
### Usage

Run the notebooks in order:
1. 01_data_exploration.ipynb - Data Cleaning, Preprocessing and Exploration
2. 02_vectorization.ipynb  - Vectorization and topic-extraction
3. 03_hyperparameter_tuning.ipynb - Exploration of the best Architecture

**Key Libraries**
- Text preprocessing:   `nltk`, `pandas`
- Vectorization and Topic models       `scikit-learn`, `gensim`
- Visualization: `matplotlib`
