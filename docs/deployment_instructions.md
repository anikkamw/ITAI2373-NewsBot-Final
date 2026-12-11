# Deployment and Execution Instructions — NewsBot Intelligence System 2.0

## Environment Requirements
- Python 3.10+ (tested in Google Colab)
- No paid external API keys required for the core pipeline

## Setup Steps
1. **Clone or open the repository** (`ITAI2373-NewsBot-Final/`) and open `notebooks/Final_NewsBot2_Anikka_Williams.ipynb` in Google Colab (or run the scripts/notebook in your Python environment).
2. **Install dependencies:**
   ```bash
   pip install -q spacy scikit-learn nltk pandas numpy matplotlib seaborn wordcloud plotly gensim transformers torch requests beautifulsoup4 networkx

3. **Download the spaCy English model:**

 ```Bash
python -m spacy download en_core_web_sm
 ```

4. **Download NLTK datasets (run once in Python):**

 ```Python
import nltk
for pkg in ['punkt', 'punkt_tab', 'stopwords', 'wordnet', 'vader_lexicon', 'averaged_perceptron_tagger', 'averaged_perceptron_tagger_eng']:
    nltk.download(pkg, quiet=True)
 ```

5. **Execute the workflow:**
    Run all cells in order (Runtime > Run all in Colab). If external news URLs are unreachable, the built-in 10-article fallback dataset runs automatically so all modules execute end-to-end.
