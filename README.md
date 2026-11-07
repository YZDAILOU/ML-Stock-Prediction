python -m venv .venv

# Mac / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1

pip install pandas numpy scikit-learn matplotlib seaborn jupyter joblib

# SpendSense ML

A beginner machine learning project focused on learning how to train, evaluate, and deploy a machine learning model to classify financial transactions into spending categories.

## Project Structure

```text
spendsense-ml/
│
├── data/
│   └── transactions.csv
│
├── notebooks/
│   └── 01_transaction_classification.ipynb
│
├── models/
│
├── src/
│
├── requirements.txt
└── README.md
```

## Folder & File Explanation

### 1. `data/` — Dataset Storage

Stores the datasets used to train and evaluate the machine learning models.

- `transactions.csv`: Contains historical transaction descriptions and their corresponding categories.
- Used as the source of data for training and testing.
- Can contain raw or processed datasets.

**Think of it as:** The collection of examples that the machine learning model learns from.

### 2. `notebooks/` — Experimentation & Learning

Stores Jupyter Notebook (`.ipynb`) files used for experimenting with machine learning.

- Explore and understand the dataset using Pandas.
- Perform data cleaning and preprocessing.
- Visualise data using Matplotlib and Seaborn.
- Experiment with different machine learning algorithms.
- Train models and evaluate their performance.

Example:
- `01_transaction_classification.ipynb`: Our first experiment to classify financial transactions using TF-IDF and Logistic Regression.

**Think of it as:** Your laboratory, where you experiment, learn, test ideas and observe results.

### 3. `models/` — Saved Machine Learning Models

Stores trained machine learning models that can be reused without having to train them from scratch every time.

- Save trained models using Joblib or Pickle.
- Load previously trained models to make predictions on new transactions.
- Store model-related preprocessing components when necessary.

Example:
- `transaction_classifier.joblib`: A trained transaction classification model.

**Think of it as:** The storage room for your trained models. Once a model has learned from the dataset, you can save it here and reuse it.

### 4. `src/` — Source Code

Contains reusable Python code that forms the actual machine learning application.

As the project grows, code developed and tested in Jupyter Notebooks can be organised into Python modules inside this folder.

Possible structure:

```text
src/
├── data_preprocessing.py
├── train.py
├── evaluate.py
└── predict.py
```

| File | Responsibility |
|---|---|
| `data_preprocessing.py` | Clean and prepare transaction data. |
| `train.py` | Train the machine learning model. |
| `evaluate.py` | Evaluate model performance using metrics such as accuracy, precision, recall and F1-score. |
| `predict.py` | Load the trained model and classify new transactions. |

**Think of it as:** The actual implementation of your ML pipeline, organised into reusable Python files rather than keeping everything in one notebook.

### 5. `requirements.txt` — Project Dependencies

Lists the external Python libraries required to run the project.

Example:

```text
pandas
numpy
scikit-learn
matplotlib
seaborn
jupyter
joblib
```

Install all dependencies using:

```bash
pip install -r requirements.txt
```

**Think of it as:** The shopping list of software libraries your project needs to work.

### 6. `README.md` — Project Documentation

Explains what the project does, how the project is structured, which technologies are used and how to set it up.

It serves as the main documentation for anyone who wants to understand or run the project.

**Think of it as:** The instruction manual for your project.

---

## How Everything Works Together

The following illustrates how the different folders and files fit into the machine learning workflow.

```text
          data/
            |
            v
     Jupyter Notebook
       notebooks/
            |
            v
    Data Preprocessing
            |
            v
      Model Training
            |
            v
     Model Evaluation
            |
            v
       Save Model
        models/
            |
            v
       src/predict.py
            |
            v
   New Transaction Input
            |
            v
   Predicted Spending Category
```

### Understanding the difference: `notebooks/` vs `src/`

This is particularly important.

| Notebooks | Source Code |
|---|---|
| Used for experimentation. | Used for reusable implementation. |
| Interactive environment. | Regular Python scripts. |
| Run code cell by cell. | Run complete scripts or import functions. |
| Useful for learning and visualisation. | Useful for building the actual application. |

For example, you might first experiment with Logistic Regression inside `01_transaction_classification.ipynb`.

Once you understand how it works, you can move the training logic into `src/train.py` so that you can execute it whenever you want.

---

## Machine Learning Workflow

Our project will follow these steps:

1. **Data Collection:** Obtain a labelled transaction dataset.
2. **Exploratory Data Analysis (EDA):** Understand the dataset, its features and category distributions.
3. **Data Preprocessing:** Clean transaction descriptions and prepare the data for training.
4. **Feature Extraction:** Use TF-IDF to convert text into numerical representations.
5. **Model Training:** Train a Logistic Regression classifier using the prepared dataset.
6. **Model Evaluation:** Evaluate the model using accuracy, precision, recall, F1-score and a confusion matrix.
7. **Model Persistence:** Save the trained model using Joblib.
8. **Inference:** Use the saved model to classify previously unseen transactions.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | ML experimentation |
| Pandas | Data manipulation |
| NumPy | Numerical computation |
| Scikit-learn | Machine learning algorithms and evaluation |
| TF-IDF | Text feature extraction |
| Logistic Regression | Transaction classification |
| Matplotlib / Seaborn | Data visualisation |
| Joblib | Saving and loading trained models |

## Development Philosophy

This project is intended as a hands-on machine learning learning experience.

Rather than immediately relying on pretrained AI models or external AI APIs, we will first understand the fundamentals of traditional machine learning.

The goal is to understand:

- How datasets are structured.
- How machine learning models learn from examples.
- How features and labels influence predictions.
- How to evaluate whether a model generalises to unseen data.
- How to save and integrate a trained model into an application.

**The priority is to understand the machine learning process, not just make the model work.**