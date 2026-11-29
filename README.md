# Negation in Short Reviews: TF-IDF versus Pretrained Sentence Embeddings

NLP course project, 2026–2027 first semester, Section 9MA2, Group 10.
Instructor: Dr. Mohammed Mosuily. Option 2: Review Sentiment Analysis.

**Experimental question:** Which method classifies short review sentences containing negation more reliably:
TF-IDF with logistic regression or pretrained sentence embeddings with logistic regression?

| Member | Student ID | Responsibilities |
|---|---|---|
| Ahmed Alshehri (Team Leader) | 2230002008 | Data acquisition, cleaning, duplicate checks and train/development/test split; definition of the negation subset; coordination of the submission and GitHub repository |
| Walid Alzahrani | 2230007172 | Method 1 (TF-IDF with logistic regression), settings chosen on development data, accuracy and macro F1 evaluation code, presentation slides, review of the final report |
| Yasir Alghamdi | 2230004157 | Method 2 (pretrained sentence embeddings with a classifier), "Try it" cell with empty-input handling, error analysis |

## Repository layout

```
├── sentiment_negation.ipynb   # the whole project: Setup, Data, Method 1, Method 2, Results, Try it, Sources
├── requirements.txt           # pinned package versions
├── data/                      # UCI Sentiment Labelled Sentences + our original examples
├── report/                    # report (.docx / .pdf), appendix
│   ├── figures/               # figures saved by the notebook (used in report and slides)
│   └── results/               # CSV tables saved by the notebook (single source of numbers)
├── presentation/              # PowerPoint slides
└── docs/                      # project brief and approved proposal
```

## How to run

The notebook runs in **local Jupyter** (JupyterLab, Notebook or VS Code), not Colab.

**Tested on:** Windows 11, Python 3.13.5, NVIDIA GeForce RTX 4070 SUPER (12 GB), CUDA 13.0, torch 2.14.1.

1. Clone the repository and enter it:
   ```
   git clone https://github.com/Adex-7/nlp-negation-sentiment.git
   cd nlp-negation-sentiment
   ```
2. Create and activate a virtual environment:
   ```
   python -m venv .venv
   .venv\Scripts\activate          # Windows  (Linux/macOS: source .venv/bin/activate)
   ```
3. Install the **CUDA build of PyTorch first**. A plain `pip install torch` on Windows installs the CPU-only build. The command we used (from https://pytorch.org/get-started/locally/):
   ```
   pip install torch==2.14.1 --index-url https://download.pytorch.org/whl/cu130
   ```
   No NVIDIA GPU? Skip this step (or use `--index-url https://download.pytorch.org/whl/cpu`).
4. Install the other packages (pinned versions):
   ```
   pip install -r requirements.txt
   ```
5. Start Jupyter (`jupyter lab`), open `sentiment_negation.ipynb` and run **Kernel → Restart & Run All**.
   The Setup cell prints the package versions and the device; on a GPU machine it should say `Device: cuda`.

**Data:** the three UCI files are committed in `data/`. If they are missing, the notebook downloads them from UCI automatically.

**Models:** the two sentence-embedding checkpoints (`all-MiniLM-L6-v2`, about 90 MB, and `all-mpnet-base-v2`, about 440 MB) download from Hugging Face on the first run, so the first run needs internet. Later runs use the local cache.

**Expected runtime (RTX 4070 SUPER):** about 25 seconds for Restart & Run All once the models are cached, about 1 minute on the first run plus the model download. It also runs on a **CPU only**: the pipeline is the same, only sentence encoding is slower (expect a few minutes).

**Outputs:** every figure is saved to `report/figures/` and every table to `report/results/` (fixed file names, used by the report and the slides). The committed outputs come from the RTX 4070 SUPER run. A CPU-only run gives the same pipeline, but the embeddings may differ by tiny floating-point amounts, so a few probabilities can differ in the last decimals.

**Reproducibility:** `RANDOM_STATE = 42` everywhere, relative paths only, no `input()` (the Try it cell uses an editable variable), and the test set is used only in the Results section.

## Dataset

D. Kotzias, "Sentiment Labelled Sentences," UCI Machine Learning Repository, 2015. doi: 10.24432/C57604.
