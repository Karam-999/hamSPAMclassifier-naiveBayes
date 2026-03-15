# Ham vs Spam Classifier (Naive Bayes)

A simple email text classification project built in Python using a **Multinomial Naive Bayes** model.

This project trains on raw email files from two folders:

- `emails/ham` for non-spam messages
- `emails/spam` for spam messages

The training and testing workflow is implemented in `main.ipynb`.

## What This Project Does

1. Reads every email file from both classes.
2. Extracts the email body text (content after the first blank line).
3. Builds a dataset in a Pandas DataFrame with:
   - `message` (email body text)
   - `class` (`ham` or `spam`)
4. Converts text to numeric features using `CountVectorizer`.
5. Trains a `MultinomialNB` classifier.
6. Predicts classes for custom example messages.

## Tech Stack

- Python
- Pandas
- scikit-learn
- Jupyter Notebook

## Project Structure

```text
hamSPAMclassifier-naiveBayes/
|-- main.ipynb
|-- emails/
|   |-- ham/
|   `-- spam/
`-- README.md
```

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/Karam-999/hamSPAMclassifier-naiveBayes.git
cd hamSPAMclassifier-naiveBayes
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install pandas scikit-learn jupyter
```

If you use `uv`, you can also run:

```bash
uv pip install pandas scikit-learn jupyter
```

## Run

1. Open `main.ipynb` in VS Code or Jupyter.
2. Run cells from top to bottom.
3. The final cell prints predictions for sample messages.

Example output from the current notebook run:

```text
['spam' 'spam' 'spam' 'ham']
```

## Notes

- Email files are read with `latin1` encoding.
- This is a baseline bag-of-words model and does not use advanced preprocessing.

## Possible Improvements

- Add train/test split and accuracy metrics.
- Add precision, recall, and confusion matrix.
- Save and load model with `joblib`.
- Add preprocessing (lowercasing, stopword removal, stemming/lemmatization).
- Create a small CLI or web UI for predictions.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
