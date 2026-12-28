# tweet-emotion-classification
Applied Machine Learning

This project predicts the emotion in a short English tweet. The six emotions are sadness, joy, love, anger, fear and surprise.

It is coursework for the module CC6057NI Applied Machine Learning.

## What the project does

Two models will be trained on the same tweets and then compared:

1. **Logistic Regression with TF-IDF**, a classical machine learning model
2. **DistilBERT**, a Transformer based deep learning model

The main measure will be macro F1, because some emotions have far fewer tweets than others. LIME will be used to show which words affected a prediction.

## Dataset

The project uses the [emotion dataset](https://huggingface.co/datasets/dair-ai/emotion) from Hugging Face, which is for educational and research use only. The split version has 20,000 tweets: 16,000 for training, 2,000 for validation and 2,000 for testing.

The dataset is not stored in this repo. The notebook downloads it, so you need an internet connection to run it.

Tweets for each emotion in the training set:

| Emotion | Label | Tweets | Share (%) |
|---|---|---|---|
| Joy | 1 | 5,362 | 33.5 |
| Sadness | 0 | 4,666 | 29.2 |
| Anger | 3 | 2,159 | 13.5 |
| Fear | 4 | 1,937 | 12.1 |
| Love | 2 | 1,304 | 8.2 |
| Surprise | 5 | 572 | 3.6 |

## Files

| File | What it is |
|---|---|
| `milestone1.ipynb` | Notebook that loads and explores the training data |
| `requirements.txt` | Python packages needed to run the notebook |

## How to run the notebook

1. Install Python and Jupyter Notebook (Anaconda includes both).
2. Download this repo: click **Code**, then **Download ZIP**, and unzip it.
3. Open a terminal in the unzipped folder and install the packages:

   ```
   pip install -r requirements.txt
   ```

4. Open `milestone1.ipynb` in Jupyter Notebook.
5. Choose **Run All Cells** from the **Run** menu.

## Progress

**Done (Milestone 1)**

- Load the training set from Hugging Face
- Count the tweets for each emotion
- Show the class imbalance in a table and a bar chart

**Next**

- Load and check the validation and test sets
- Preprocess the tweets and create the TF-IDF features
- Train and tune Logistic Regression
- Fine-tune DistilBERT
- Compare both models on the test set
- Explain some predictions with LIME

## Reference

Saravia, E. *et al.* (2018) 'CARER: contextualized affect representations for emotion recognition', *Proceedings of the 2018 Conference on Empirical Methods in Natural Language Processing*. Brussels, Belgium, October–November 2018. Association for Computational Linguistics, pp. 3687–3697. Available at: https://aclanthology.org/D18-1404/ (Accessed: 25 December 2026).
