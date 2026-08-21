# 🚖 Sentiment Analysis of Online Ride-Sharing Reviews in Bangladesh using Deep Learning

[![Python](https://img.shields.io/badge/Python-3.7%2B-blue)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)](https://www.tensorflow.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

A B.Sc. final year thesis project (Daffodil International University, Dept. of CSE) that applies deep learning to classify the sentiment of user reviews on Bangladeshi ride-sharing platforms — **Uber, Pathao, and Obhai** — as **positive** or **negative**. Four architectures (LSTM, CNN, Simple RNN, and DNN) are trained and benchmarked on real-world review data collected from Facebook and the Play Store.

> 📄 **Full report:** [`docs/Full_Thesis_Report.pdf`](docs/Full_Thesis_Report.pdf)

---

## 📌 Overview

Ride-sharing platforms rely heavily on customer reviews to build trust and attract new users. This project investigates how well deep neural networks can automatically classify the sentiment of these reviews, helping platforms surface and act on negative feedback at scale.

**Key highlights:**
- 495 labeled rider reviews scraped from Facebook pages of Uber, Pathao, and Obhai
- Text preprocessing pipeline: cleaning, tokenization, GloVe (100d) word embeddings
- Four deep learning architectures trained and compared: **LSTM, CNN, Simple RNN, DNN**
- Evaluation via accuracy, precision, recall, F1-score, confusion matrices, and ROC-AUC

## 🏆 Results

| Model         | Accuracy | Precision | Recall | F1-Score | AUC  |
|---------------|:--------:|:---------:|:------:|:--------:|:----:|
| RNN (LSTM)    | 84%      | 0.82      | 0.77   | 0.79     | 0.91 |
| CNN           | 87%      | 0.84      | 0.85   | 0.84     | 0.92 |
| **Simple RNN**| **92%**  | **0.90**  | **0.90**| **0.90**| 0.93 |
| DNN           | 65%      | 0.52      | 0.52   | 0.51     | 0.70 |

The **Simple RNN** model achieved the best overall performance, closely followed by CNN, while the DNN baseline lagged significantly — showing that sequence-aware architectures better capture the linguistic patterns in short, informal ride-sharing reviews.

![Model Performance Comparison](images/model_accuracy_comparison.png)

## 🗂️ Repository Structure

```
.
├── notebooks/
│   └── sentiment_analysis_ride_sharing.ipynb   # Full training/evaluation pipeline (Colab-ready)
├── data/
│   └── ride_sharing_reviews_dataset.xlsx       # 495 labeled reviews (Comments, Tag, Platform)
├── docs/
│   ├── Full_Thesis_Report.pdf                  # Complete thesis document
│   └── related_work_summary.xlsx               # Literature review reference table
├── images/                                     # (optional) exported plots/figures
├── requirements.txt
├── LICENSE
└── README.md
```

## 📊 Dataset

- **Source:** Public reviews/comments scraped from the official Facebook pages of Uber, Pathao, and Obhai (Bangladesh)
- **Size:** 495 labeled samples
- **Columns:**
  | Column     | Description                              |
  |------------|-------------------------------------------|
  | `Comments` | Raw review text                            |
  | `Tag`      | Sentiment label — `P` (Positive) / `N` (Negative) |
  | `Platform` | Ride-sharing platform (Uber / Pathao / Obhai) |
- **Class balance:** ~150 positive vs. ~340 negative reviews

> ⚠️ Reviews were manually annotated by human raters with an inter-rater agreement of ~87%.

## 🧠 Methodology

1. **Data Collection** — Web scraping (Selenium / BeautifulSoup) + Facebook Graph API
2. **Preprocessing** — HTML tag removal, punctuation/stopword filtering, lowercasing, tokenization, spelling correction
3. **Embeddings** — Pre-trained [GloVe](https://nlp.stanford.edu/projects/glove/) (100-dimensional) word vectors
4. **Modeling** — LSTM, CNN (Conv1D + GlobalMaxPooling), Simple RNN, and DNN built with TensorFlow/Keras
5. **Training** — 80/20 train-test split, Adam optimizer, binary cross-entropy loss, early stopping + checkpointing
6. **Evaluation** — Accuracy, precision, recall, F1-score, confusion matrix, ROC-AUC

## ⚙️ Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/ride-sharing-sentiment-analysis.git
cd ride-sharing-sentiment-analysis
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the notebook
Open `notebooks/sentiment_analysis_ride_sharing.ipynb` in Jupyter or Google Colab.

> **Note:** The notebook was originally developed in Google Colab and downloads GloVe embeddings (`glove.6B.zip`) at runtime. If running locally, download the embeddings from [nlp.stanford.edu/data/glove.6B.zip](http://nlp.stanford.edu/data/glove.6B.zip) and update the file paths accordingly (they currently reference Colab's `/content/` directory).

## 🛠️ Tech Stack

- Python 3.7+
- TensorFlow / Keras
- scikit-learn
- pandas, NumPy
- NLTK, WordCloud
- Matplotlib, Seaborn

## 📖 Citation

If you use this work, please cite:

```
Rahman, M. O. (2024). Analyzing the Sentiment of the Reviews of the Online 
Ride-Sharing Platforms of Bangladesh Using Deep Learning Approaches. 
B.Sc. Thesis, Department of CSE, Daffodil International University.
```

## 👤 Author

**Md. Obaydur Rahman**
ID: 201-15-3370 · Department of CSE · Daffodil International University

Supervised by **Md. Jahidul Alam** (Lecturer, CSE, DIU) and co-supervised by **Md. Aynul Hasan Nahid** (Lecturer, CSE, DIU)

## 📄 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
