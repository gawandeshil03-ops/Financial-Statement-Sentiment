<div align="center">

# Financial Statement Sentiment Analysis

### SEC 10-K MD&A extraction, sentence-level financial sentiment classification, and model comparison

![Python](https://img.shields.io/badge/Python-Legacy%20Notebook-3776AB?style=flat-square&logo=python&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-Sentence%20Classification-6A5ACD?style=flat-square)
![SEC EDGAR](https://img.shields.io/badge/Data-SEC%20EDGAR-003366?style=flat-square)
![Keras](https://img.shields.io/badge/Deep%20Learning-Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![License](https://img.shields.io/badge/License-Check%20Source-lightgrey?style=flat-square)

**[Overview](#project-overview) · [Pipeline](#end-to-end-pipeline) · [Models](#sentiment-models) · [Results](#experiment-results) · [Run](#getting-started) · [Limitations](#limitations-and-modernization)**

</div>

## Project Overview

This project analyzes sentiment in the **Management's Discussion and Analysis (MD&A)** section of SEC Form 10-K filings. It builds a complete textual-analysis workflow—from collecting filings and extracting Item 7 text to preparing labeled sentences, training three sentiment models, and comparing their performance over repeated experiments.

The project combines a finance-specific dictionary baseline with two neural approaches using pretrained **GloVe 50-dimensional word embeddings**.

> **Compatibility note:** The notebooks were created in 2018 and contain legacy Python 2 syntax, `urllib2`, TensorFlow 1.x APIs, and older Keras imports. They require a compatible legacy environment or code modernization before running with current Python packages.

## Business and Research Objective

Financial disclosures contain tone and language that may not be captured by numeric statements alone. This project explores whether sentence-level sentiment in 10-K MD&A text can be classified as:

| Label | Sentiment | Labeled sentences |
|---:|---|---:|
| `0` | Negative | 193 |
| `1` | Neutral | 479 |
| `2` | Positive | 328 |

The supplied labeled dataset contains **1,000 labeled sentences** within a collection of approximately **13,464 usable sentence records**. Unlabeled records use label `5`.

## End-to-End Pipeline

```text
S&P 500 ticker and CIK list
   ↓
SEC EDGAR filing discovery
   ↓
10-K HTML download
   ↓
Item 7 / MD&A extraction
   ↓
Sentence tokenization and sampling
   ↓
Manual sentiment labels
   ↓
Dictionary and neural sentiment models
   ↓
Repeated train/test experiments
   ↓
Accuracy, precision, recall, F1, and confusion matrices
```

<details>
<summary><strong>Stage 1 — Discover and download SEC filings</strong></summary>

Notebook: `p1_edgarDownloadHTML_version1_2018May.ipynb`

- Loads S&P 500 tickers and CIK identifiers.
- Queries SEC EDGAR filing pages.
- Locates Form 10-K documents.
- Downloads filing HTML.
- Extracts the Item 7 MD&A section.
- Stores filing links and metadata in `data/Links.csv`.

The notebook builds on an SEC filing-extraction tutorial and records substantial project-specific modifications.

</details>

<details>
<summary><strong>Stage 2 — Convert MD&A HTML into sentence text</strong></summary>

Notebook: `p2_edgarExtractTXTfromHTML_version01_2018May.ipynb`

- Reads downloaded Item 7 HTML files.
- Removes markup using Beautiful Soup.
- Converts filing text into individual sentences with NLTK.
- Writes sentence-level text files for downstream sampling and labeling.

</details>

<details>
<summary><strong>Stage 3 — Build the train/test labeling dataset</strong></summary>

Notebook: `p3_edgarTrainTest_version01_2018May.ipynb`

- Randomly samples filings.
- Randomly samples sentences within selected filings.
- Prepares sentences for manual labeling.
- Retains filing name, sentence count, sentence index, and word count as metadata.

</details>

<details open>
<summary><strong>Stage 4 — Train and evaluate three sentiment models</strong></summary>

Notebook: `p4_SentenceSentimentPrediction_10K_version 04MultipleRun_2018May.ipynb`

- Loads manually labeled sentences.
- Parses and normalizes sentence text.
- Loads Loughran-McDonald positive and negative dictionaries.
- Loads pretrained GloVe 50d embeddings.
- Trains and evaluates three sentiment approaches.
- Repeats randomized train/test experiments 100 times.
- Saves performance measurements to `res_df.csv`.

</details>

<details>
<summary><strong>Stage 5 — Compare model performance</strong></summary>

Notebook: `p5_ModelComparisons_10K_version 01_2018May.ipynb`

- Summarizes training and test accuracy.
- Compares overall and class-level precision, recall, and F1.
- Normalizes confusion-matrix results.
- Uses boxplots and descriptive statistics to compare model stability.

</details>

## Sentiment Models

| Code | Model | Method |
|---|---|---|
| `LM` | Loughran-McDonald baseline | Counts finance-specific positive and negative terms and assigns sentiment from the normalized difference |
| `GV` | GloVe-average neural model | Averages pretrained word vectors and passes the representation through a dense classifier |
| `NN` | Sequence neural network | Converts sentences into word-index sequences and learns from pretrained embedding representations |

### Dictionary Scoring

The dictionary baseline calculates:

```text
(positive word count - negative word count)
------------------------------------------------
(positive word count + negative word count)
```

The resulting score is divided into negative, neutral, and positive classes using thresholds defined in the notebook.

## Experiment Results

The included `res_df.csv` contains **600 evaluation rows**:

```text
3 models × 2 dataset splits × 100 randomized trials
```

### Mean Test Performance

| Model | Accuracy | Overall F1 | Precision | Recall |
|---|---:|---:|---:|---:|
| GloVe Average (`GV`) | **0.597** | **0.582** | 0.582 | **0.597** |
| Neural Network (`NN`) | 0.593 | 0.566 | **0.585** | 0.593 |
| Loughran-McDonald (`LM`) | 0.500 | 0.469 | 0.524 | 0.500 |

<details>
<summary><strong>Interpretation</strong></summary>

- The GloVe-average model produced the highest mean test accuracy and overall F1.
- The neural network achieved similar mean test accuracy and the highest mean test precision.
- The dictionary baseline was substantially simpler but underperformed the embedding-based models.
- The neural network's higher training accuracy relative to test accuracy suggests a larger generalization gap.
- The labeled data is class-imbalanced, with neutral sentences representing nearly half of the labeled sample.

These values summarize the experiment output supplied in `res_df.csv`; they are not newly trained benchmark results.

</details>

## Repository Structure

```text
TextualAnalysis/
├── data/
│   ├── Links.csv
│   ├── LoughranMcDonald_MasterDictionary_2016.csv
│   ├── LoughranMcDonald_MasterDictionary_2016.xlsx
│   ├── LoughranMcDonald_Negative.csv
│   ├── LoughranMcDonald_Positive.csv
│   └── SP500Tickers_20180501.csv
├── p1_edgarDownloadHTML_version1_2018May.ipynb
├── p2_edgarExtractTXTfromHTML_version01_2018May.ipynb
├── p3_edgarTrainTest_version01_2018May.ipynb
├── p4_SentenceSentimentPrediction_10K_version 04MultipleRun_2018May.ipynb
├── p5_ModelComparisons_10K_version 01_2018May.ipynb
├── new_trtest_10K.csv
├── new_trtest_10K_labelled.csv
├── trtest_10K.csv
├── res_df.csv
├── TextualAnalysis_10K_Paper_May2018_MA-V1.pdf
└── README.md
```

## Data Files

<details>
<summary><strong>View data inventory</strong></summary>

| File | Purpose |
|---|---|
| `SP500Tickers_20180501.csv` | S&P 500 ticker, security, and CIK mapping |
| `Links.csv` | SEC filing metadata and document links |
| `LoughranMcDonald_MasterDictionary_2016.*` | Finance-domain dictionary and word attributes |
| `LoughranMcDonald_Positive.csv` | Positive financial terms |
| `LoughranMcDonald_Negative.csv` | Negative financial terms |
| `trtest_10K.csv` | Sampled sentence records |
| `new_trtest_10K.csv` | Revised sampled sentence collection |
| `new_trtest_10K_labelled.csv` | Labeled and unlabeled sentence records |
| `res_df.csv` | Repeated model evaluation results |

</details>

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/MAydogdu/TextualAnalysis.git
cd TextualAnalysis
```

### 2. Choose an Execution Strategy

<details open>
<summary><strong>Option A — Reproduce the historical notebooks</strong></summary>

Create an isolated environment compatible with the notebook code. The notebooks depend on legacy APIs, including:

- Python 2-style syntax and `urllib2`
- TensorFlow 1.x
- Legacy standalone Keras
- pandas and NumPy
- scikit-learn
- NLTK
- Beautiful Soup
- Matplotlib and Seaborn
- Graphviz / pydot for optional model diagrams

Exact dependency versions are not included in the project, so environment reconstruction may require iteration.

</details>

<details>
<summary><strong>Option B — Modernize the project</strong></summary>

Recommended modernization targets:

- Replace `urllib2` with `requests` or `urllib.request`.
- Convert Python 2 print statements and binary CSV handling to Python 3.
- Replace `tensorflow.set_random_seed` with current TensorFlow random seeding.
- Update deprecated Keras imports to `tensorflow.keras`.
- Add a reproducible `requirements.txt` or environment file.
- Add SEC-compliant request headers, throttling, and retry behavior.
- Replace notebook-relative paths with configurable project paths.

</details>

### 3. Download the Missing GloVe File

The classification notebook expects:

```text
data/glove.6B.50d.txt
```

This embedding file is referenced by the notebook but is **not included** in the supplied archive. Download the official GloVe 6B embeddings and place the 50-dimensional file at the expected path, subject to its license and usage terms.

### 4. Run the Notebooks in Order

```text
p1 → p2 → p3 → manual labeling → p4 → p5
```

If you only want to inspect the included experiment results, open `p5_ModelComparisons_10K_version 01_2018May.ipynb` with `res_df.csv` available in the project root.

## Limitations and Modernization

- The code targets historical SEC pages and software APIs from 2018.
- The original HTML and extracted text directories are not included.
- The required GloVe embedding file is not included.
- Only 1,000 sentences are labeled, and the classes are imbalanced.
- Random sentence splitting may allow sentences from related filings or companies to appear across train and test sets.
- Dictionary rules do not fully capture negation, context, or forward-looking financial language.
- The experiment does not compare current transformer-based financial language models.
- Repeated trials are useful for stability analysis but do not replace company- or time-aware validation.

## Recommended Next Steps

- Upgrade the entire workflow to Python 3.
- Package SEC ingestion, preprocessing, training, and evaluation as reusable modules.
- Introduce filing-level or company-level train/test splits.
- Use stratified cross-validation and class weighting.
- Compare TF-IDF baselines, logistic regression, and gradient boosting.
- Benchmark FinBERT or another finance-domain transformer.
- Add experiment tracking and deterministic configuration.
- Create automated tests for Item 7 extraction and sentence parsing.


---

## Portfolio Contact

**Shil Gawande**  
[LinkedIn](https://www.linkedin.com/in/shilgawande2004) · [GitHub](https://github.com/gawandeshil03-ops) · [+91 9172937014](tel:+919172937014)

<div align="center">

If this project helped your research, consider citing the original sources and documenting your modernization work.

</div>
