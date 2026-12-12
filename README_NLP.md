# Natural Language Processing (NLP) Lab

A collection of Jupyter Notebook programs for learning and practicing Natural Language Processing using Python, **NLTK**, and **spaCy**.

The notebooks cover text preprocessing, language models, grammar parsing, semantic resources, named entity recognition (NER), and relation extraction.

## Repository contents

| Notebook | Topic |
|---|---|
| `00_Setup.ipynb` | One-time installation of Python packages, spaCy English model, and NLTK datasets |
| `01_Sentence_Word_Tokenization.ipynb` | Sentence and word tokenization |
| `02_Stopword_Removal.ipynb` | Stop-word removal |
| `03_Stemming.ipynb` | Stemming |
| `04_Lemmatization.ipynb` | Lemmatization |
| `05_Ngram_Models.ipynb` | N-gram language models |
| `06_Rule_Based_POS_Tagging.ipynb` | Rule-based part-of-speech tagging |
| `07_CFG_Parser.ipynb` | Context-Free Grammar (CFG) parsing |
| `08_PCFG_Parser.ipynb` | Probabilistic Context-Free Grammar (PCFG) parsing |
| `09_WordNet_Similarity.ipynb` | Synonym detection and word similarity using WordNet |
| `10_PropBank.ipynb` | Semantic roles using PropBank |
| `11_FrameNet.ipynb` | Frame semantics using FrameNet |
| `12_NLTK_NER.ipynb` | Named Entity Recognition using NLTK |
| `13_NLTK_Relation_Extraction.ipynb` | Relation extraction and evaluation using NLTK |
| `14_spaCy_NER.ipynb` | Named Entity Recognition using spaCy |
| `15_spaCy_Relation_Extraction.ipynb` | Relation extraction and evaluation using spaCy |

## 1. Install Anaconda Navigator

Anaconda Navigator is a desktop application for managing Python environments and launching tools such as Jupyter Notebook.

1. Visit the official [Anaconda Distribution download page](https://www.anaconda.com/download).
2. Download the installer for your operating system (Windows, macOS, or Linux).
3. Run the installer and follow the installation prompts. The default options are suitable for most users.
4. Once installation is complete, open **Anaconda Navigator** from the Start menu (Windows) or Applications folder (macOS).

Anaconda Distribution includes Python and the Conda environment manager; you do not need to install Python separately for this setup.

## 2. Install or launch Jupyter Notebook

1. Open **Anaconda Navigator**.
2. Find the **Jupyter Notebook** tile.
3. Click **Launch**. Your browser should open the Jupyter file browser, usually at `http://localhost:8888/tree`.

If Jupyter Notebook is not installed, open **Anaconda Prompt** (Windows) or a terminal where Conda is available and run:

```bash
conda install -c conda-forge notebook -y
```

Then launch it with:

```bash
jupyter notebook
```

You can use JupyterLab instead, if preferred:

```bash
conda install -c conda-forge jupyterlab -y
jupyter lab
```

## 3. Download this repository

### Option A — Download ZIP

1. Open the [NLP repository](https://github.com/rohithk2626/NLP).
2. Click the green **Code** button.
3. Select **Download ZIP**.
4. Extract the downloaded ZIP file to a folder you can easily locate, such as Documents.

### Option B — Clone with Git

If Git is installed, open Anaconda Prompt or a terminal and run:

```bash
git clone https://github.com/rohithk2626/NLP.git
cd NLP
```

If Git is not installed, use the ZIP method or install it from [git-scm.com](https://git-scm.com/downloads).

## 4. Set up the NLP environment

The repository includes `00_Setup.ipynb`, which contains the setup commands used by these notebooks. It installs the versions specified by the repository and downloads the required language model and NLTK data.

### Recommended: use a separate Conda environment

In Anaconda Prompt or a terminal, run:

```bash
conda create -n nlp-lab python=3.11 -y
conda activate nlp-lab
conda install -c conda-forge notebook ipykernel -y
```

Open Jupyter from this activated environment:

```bash
jupyter notebook
```

In Jupyter, select the **Python (nlp-lab)** kernel when opening a notebook. If that kernel is not listed, register it:

```bash
python -m ipykernel install --user --name nlp-lab --display-name "Python (nlp-lab)"
```

### Install the packages used by the repository

Open `00_Setup.ipynb` in Jupyter and run its cells from top to bottom. The package installation cell is:

```python
%pip install nltk==3.9.2 spacy==3.8.11
```

The next cell downloads the small English spaCy model used by the spaCy notebooks:

```python
import sys
import subprocess
subprocess.check_call([sys.executable, "-m", "spacy", "download", "en_core_web_sm"])
```

The setup notebook then downloads the NLTK datasets required by the repository:

```python
import nltk

for resource in [
    "punkt_tab", "stopwords", "wordnet", "omw-1.4",
    "treebank", "propbank", "framenet_v17",
    "averaged_perceptron_tagger_eng",
    "maxent_ne_chunker_tab", "words"
]:
    nltk.download(resource, raise_on_error=True)
```

**Important:** Run the setup notebook using the same Jupyter kernel/environment that you will use for the lab notebooks. Internet access is required for installing packages and downloading datasets/models. Restart the Jupyter kernel after package installation if imports still show errors.

## 5. Open and run the lab notebooks

1. Start Jupyter Notebook from Anaconda Navigator, or run `jupyter notebook` in the activated terminal.
2. In the Jupyter file browser, navigate to the folder where you extracted or cloned this repository.
3. Open the `NLP` folder.
4. Open `00_Setup.ipynb` first and complete the setup.
5. Open the lab notebook you want to practice, for example `01_Sentence_Word_Tokenization.ipynb`.
6. Select the first code cell and click **Run**, or press **Shift + Enter**.
7. Continue running cells from top to bottom and read the output shown below each cell.

### Useful Jupyter shortcuts

| Action | Shortcut |
|---|---|
| Run current cell and move to the next | `Shift + Enter` |
| Run current cell | `Ctrl + Enter` |
| Save notebook | `Ctrl + S` |
| Insert cell below (command mode) | `B` |
| Insert cell above (command mode) | `A` |
| Restart kernel | Kernel → Restart |

Run cells in order. Later cells may depend on variables, imports, or functions defined earlier in the notebook.

## 6. Suggested learning order

A useful order for practicing the notebooks is:

1. `00_Setup.ipynb`
2. `01_Sentence_Word_Tokenization.ipynb`
3. `02_Stopword_Removal.ipynb`
4. `03_Stemming.ipynb`
5. `04_Lemmatization.ipynb`
6. `05_Ngram_Models.ipynb`
7. `06_Rule_Based_POS_Tagging.ipynb`
8. `07_CFG_Parser.ipynb`
9. `08_PCFG_Parser.ipynb`
10. `09_WordNet_Similarity.ipynb`
11. `10_PropBank.ipynb`
12. `11_FrameNet.ipynb`
13. `12_NLTK_NER.ipynb`
14. `13_NLTK_Relation_Extraction.ipynb`
15. `14_spaCy_NER.ipynb`
16. `15_spaCy_Relation_Extraction.ipynb`

## 7. Troubleshooting

### `ModuleNotFoundError: No module named 'nltk'` or `spacy`

Make sure the correct Jupyter kernel is selected. Then run this in a notebook cell:

```python
%pip install nltk==3.9.2 spacy==3.8.11
```

Restart the kernel after installation.

### NLTK reports that a resource is missing

Run the relevant download command in a notebook cell. For example:

```python
import nltk
nltk.download('punkt_tab')
nltk.download('stopwords')
nltk.download('wordnet')
```

For this repository, the complete list of resources is included in `00_Setup.ipynb`.

### spaCy reports that `en_core_web_sm` is missing

Run this in Anaconda Prompt or a terminal belonging to the active environment:

```bash
python -m spacy download en_core_web_sm
```

Then restart the Jupyter kernel.

### Jupyter is using the wrong Python environment

Activate the intended environment before starting Jupyter:

```bash
conda activate nlp-lab
jupyter notebook
```

If needed, register the environment as a kernel using the `ipykernel` command in the setup section, then select **Python (nlp-lab)** from the notebook's Kernel menu.

### A notebook cell appears to be stuck

Some notebooks load language datasets or models the first time they run. Allow the download to finish. If the kernel stops responding, use **Kernel → Interrupt**, then restart the kernel and run the cells again from the beginning.

## 8. Requirements

- Anaconda Distribution / Conda
- Jupyter Notebook (or JupyterLab)
- Python 3.11 in the recommended environment
- NLTK 3.9.2
- spaCy 3.8.11
- spaCy English model `en_core_web_sm`
- NLTK datasets listed in `00_Setup.ipynb`

## 9. Official documentation

- [Anaconda Distribution](https://www.anaconda.com/download)
- [Anaconda documentation](https://docs.anaconda.com/)
- [Jupyter Notebook](https://jupyter.org/)
- [NLTK documentation](https://www.nltk.org/)
- [spaCy documentation](https://spacy.io/usage)

---

These notebooks are intended for educational and NLP laboratory practice. If you encounter an error, first check that the required package, dataset, model, and Jupyter kernel are installed in the same Python environment.
