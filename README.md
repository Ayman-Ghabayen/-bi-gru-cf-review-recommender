# Bi-GRUCF: Review-Based Collaborative Filtering with Bi-GRU and Attention

Implementation and resources for the paper:
**"Enhancing Collaborative Filtering with Deep Neural Networks and User Reviews"**
Ghabayen, A. S., Elaklouk, A. M. S., Zunaidi, M. R., Mat Diah, N., Khan, A. A., & Prabuwono, A. S. (2024). *Preprints.org.*
`doi:10.20944/preprints202410.1949.v1`

---

## Overview
**Bi-GRUCF** is a deep neural recommendation model that combines collaborative filtering with information extracted from **user review text**. It uses a **bidirectional GRU (Bi-GRU)** with an **attention mechanism** to learn rich representations from reviews and fuse them with user–item interaction signals to improve rating prediction and recommendation quality.

## Motivation
Classic collaborative filtering relies only on the rating matrix and struggles with sparsity and cold-start. User reviews contain detailed opinions that explain *why* a user rated an item a certain way. Bi-GRUCF leverages this text to produce more accurate, more explainable recommendations.

## Method (high level)
1. **Preprocessing** — clean and tokenize review text; build user/item review documents.
2. **Embedding** — map tokens to word embeddings.
3. **Bi-GRU encoder** — encode review sequences in both directions.
4. **Attention** — weight the most informative words/sentences.
5. **Fusion** — combine the learned text representation with collaborative (user–item) features.
6. **Prediction** — output the predicted rating / recommendation score.

```
reviews ─► embedding ─► Bi-GRU ─► attention ─┐
                                             ├─► fusion ─► rating prediction
user–item interaction features ──────────────┘
```

## Repository structure
```
bi-gru-cf-review-recommender/
├── README.md
├── requirements.txt
├── data/            # dataset description / download links (e.g., Amazon, Yelp reviews)
├── src/
│   ├── preprocess.py
│   ├── model.py     # Bi-GRU + attention architecture
│   └── train.py
├── notebooks/
└── results/
```

## Datasets
Describe the dataset(s) used (e.g., Amazon product reviews / Yelp). Add download links here.
> Do not commit large data files — link to the source or provide a small sample.

## Results
| Metric | Bi-GRUCF | Baseline (CF) |
|---|---|---|
| RMSE | _add_ | _add_ |
| MAE  | _add_ | _add_ |

_(Fill in the numbers reported in the paper.)_

## Getting started
```bash
git clone https://github.com/Ayman-Ghabayen/bi-gru-cf-review-recommender.git
cd bi-gru-cf-review-recommender
pip install -r requirements.txt
python src/train.py
```

## Citation
```bibtex
@article{ghabayen2024bigrucf,
  title   = {Enhancing Collaborative Filtering with Deep Neural Networks and User Reviews},
  author  = {Ghabayen, Ayman S. and Elaklouk, Ahmed M. S. and Zunaidi, M. R. and Mat Diah, N. and Khan, A. A. and Prabuwono, A. S.},
  journal = {Preprints.org},
  year    = {2024},
  doi     = {10.20944/preprints202410.1949.v1}
}
```

## Author
**Ayman Ghabayen, Ph.D.** — [Google Scholar](https://scholar.google.com/citations?user=DE4HIMEAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/ayman-ghabayen/) · [ORCID](https://orcid.org/0000-0002-2271-9994)
