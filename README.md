# Sentiment Analysis with DistilBERT | NLP Capstone

An end-to-end Natural Language Processing (NLP) project that uses **DistilBERT** for text sentiment classification. The project covers the complete NLP workflow, including text preprocessing, tokenization, transformer-based embeddings, model fine-tuning, evaluation, explainability, and deployment.

## Project Overview

This project implements a transformer-based sentiment analysis system using DistilBERT to classify text into positive and negative sentiment categories.

It demonstrates how modern NLP techniques can be applied to build, evaluate, interpret, and deploy a deep learning model.

### Key Features

- Text preprocessing and cleaning
- DistilBERT tokenization
- Contextual embeddings using transformer architecture
- Fine-tuning a pre-trained DistilBERT model
- Sentiment classification (Positive / Negative)
- Model evaluation using standard classification metrics
- SHAP-based model explainability
- Attention heatmap visualization
- Interactive Gradio web application

## Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| NLP & Transformers | Hugging Face Transformers, DistilBERT |
| Deep Learning | PyTorch |
| Data Processing | Pandas, NumPy |
| Model Evaluation | Scikit-learn |
| Explainable AI | SHAP |
| Visualization | Matplotlib, Seaborn |
| Deployment | Gradio |

## Project Structure

```text
Sentiment_Analysis-BERT/
│
├── Output/
│   ├── Positive_example.png
│   ├── negative_example.png
│   ├── attention_heatmap.png
│   ├── confusion_matrix.png
│   └── report.json
│
├── README.md
├── app.py
├── explain.py
├── requirements.txt
└── train.py
```

## NLP Pipeline

The project follows a complete end-to-end NLP workflow:

### 1. Text Preprocessing
- Remove HTML tags.
- Clean unnecessary whitespace.
- Prepare text for tokenization.

### 2. Tokenization & Embeddings
- Use the DistilBERT tokenizer.
- Convert text into token IDs and attention masks.
- Generate contextual representations through transformer self-attention.

### 3. Model Training
- Load a pre-trained DistilBERT model.
- Add a classification head.
- Fine-tune the model for sentiment classification.
- Train for 2 epochs.

### 4. Model Evaluation

Evaluate model performance using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### 5. Model Explainability

Apply Explainable AI (XAI) techniques to understand model predictions:

- **SHAP:** Identifies token-level contributions to sentiment predictions.
- **Attention Visualization:** Generates attention heatmaps to explore attention patterns within the transformer model.

### 6. Deployment

Deploy an interactive sentiment analysis interface using Gradio, allowing users to enter text and obtain sentiment predictions.

## Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/Alishba-Haroon/Sentiment_Analysis-BERT-.git
```

**2. Navigate to the project directory**

```bash
cd Sentiment_Analysis-BERT-
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

## How to Run

**Step 1: Train and evaluate the model**

```bash
python train.py
```

This step fine-tunes DistilBERT, evaluates the model, and generates evaluation outputs.

**Step 2: Generate explainability visualizations**

```bash
python explain.py
```

This generates SHAP explanations and attention heatmap visualizations.

**Step 3: Launch the Gradio application**

```bash
python app.py
```

Open the local Gradio URL displayed in the terminal to interact with the application.

## Results & Visualizations

The project generates the following outputs:

| Output | Description |
|---|---|
| `confusion_matrix.png` | Visual representation of classification performance |
| `attention_heatmap.png` | Transformer attention visualization |
| `Positive_example.png` | Example of positive sentiment explanation |
| `negative_example.png` | Example of negative sentiment explanation |
| `report.json` | Model evaluation metrics |

### Confusion Matrix

![Confusion Matrix](Output/confusion_matrix.png)

### Attention Heatmap

![Attention Heatmap](Output/attention_heatmap.png)

### Positive Sentiment Explanation

![Positive Example](Output/Positive_example.png)

### Negative Sentiment Explanation

![Negative Example](Output/negative_example.png)

## Model Performance

Evaluation metrics are saved in:

```text
Output/report.json
```

The following metrics are used to assess the model:

- Accuracy
- Precision
- Recall
- F1-score

*Actual evaluation scores can be added here after reviewing the generated report.*

## Learning Outcomes

Through this project, I gained practical experience in:

- Building an end-to-end transformer-based NLP pipeline.
- Working with pre-trained language models.
- Fine-tuning DistilBERT for text classification.
- Evaluating deep learning models.
- Applying SHAP for model interpretability.
- Visualizing transformer attention.
- Deploying NLP applications using Gradio.

## Future Improvements

- Experiment with different transformer architectures such as BERT and RoBERTa.
- Perform hyperparameter optimization.
- Compare fine-tuned transformer models.
- Improve model interpretability techniques.
- Deploy the application to a cloud platform.

## Author

**Alishba Haroon**

AI & Machine Learning Engineer

---

*Built as an NLP Capstone Project to demonstrate transformer-based sentiment analysis, explainable AI, and model deployment.*
