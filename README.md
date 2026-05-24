# Gulf ABSA — Decoding Public Discourse on National Transformation

An Aspect-Based Sentiment Analysis model for Arabic and English public discourse around Gulf transformation initiatives — NEOM, Vision 2030, and UAE development.

Built using transfer learning on CAMeLBERT-Mix, a pre-trained Arabic transformer model.

## What this project does

This model reads a comment in Arabic or English and predicts:
1. **Which aspect** of the initiative it's about — society, environment, or governance
2. **Whether the sentiment** is positive or negative

It is designed to help government communications teams, public sector consultancies, and development authorities understand not just *whether* people are reacting positively or negatively, but *what specifically* they're reacting to.

## Why it matters

There is no existing tool that does aspect-based sentiment analysis on Arabic public discourse for Gulf governance topics. English ABSA exists. Arabic general sentiment analysis exists. The intersection — Arabic + aspect-level + governance — does not. This project is a proof of concept that closing that gap is feasible.

## What's in this repository

- `gulf_absa_training.ipynb` — the full training notebook (data loading, preprocessing, fine-tuning, evaluation)
- `gulf_dataset_v2.csv` — the cleaned annotated dataset used for training
- `confusion_matrices.png` — visualizations of model performance
- `sentiment_by_initiative.png` — sentiment distribution across initiatives

## Results

- **Sentiment classification:** 82% accuracy, macro F1 of 0.82
- **Aspect classification:** 74% accuracy, macro F1 of 0.51
- Society discourse classified most reliably (F1 0.85)
- Governance category weakest due to limited training examples

## Known limitations

This is a proof of concept, not a production-grade model.
- Trained on 494 rows — small for transformer fine-tuning
- Class imbalance across aspect categories
- Single-annotator dataset

## What would improve it

- A larger annotated corpus, with oversampling of underrepresented categories
- Back-translation augmentation for Arabic
- Migration to a multilingual model like XLM-RoBERTa for better Arabic-English code-switching handling

## How to use

1. Open `gulf_absa_training.ipynb` in Google Colab
2. Upload `gulf_dataset_v2.csv` to your Colab session
3. Run cells in order — the notebook handles everything from preprocessing through evaluation

## About

Built by Nader Akoum. Informed by professional experience in community mobilization and stakeholder engagement, including that of model's premise (i.e. with development authorities across multiple governorates in Saudi Arabia).

Open to conversations about applying this in real consulting or government contexts. Reach me on LinkedIn.
