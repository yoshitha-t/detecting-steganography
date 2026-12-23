# Detecting Steganography

## Project Overview
This project focuses on detecting hidden information embedded in ordinary-looking text using linguistic steganography and machine learning.

GPT-2 generates clean and steganographic text. A custom token-selection mechanism embeds secret binary information into generated text. Linguistic features are extracted and used to train machine-learning classifiers to identify potentially steganographic text.

## Project Objectives
- Generate clean and steganographic text using GPT-2.
- Implement low-strength and high-strength embedding schemes.
- Create a custom text dataset.
- Extract 12 linguistic features.
- Train and compare supervised machine-learning models.
- Evaluate detection performance after paraphrasing.
- Develop an interactive Gradio detection application.

## Dataset Description

The custom-generated dataset contains 40 English text samples.

| Category | Samples |
|---|---:|
| Clean | 20 |
| Low-strength Steganographic | 10 |
| High-strength Steganographic | 10 |
| **Total** | **40** |

## Machine Learning Models
1. Logistic Regression
2. Support Vector Machine (SVM)
3. Random Forest
4. Extra Trees Classifier

## Linguistic Features
Twelve features are extracted, including:
- Character count
- Word count
- Sentence count
- Average word length
- Average sentence length
- Lexical diversity
- Punctuation counts
- Uppercase count
- Repeated word count

## Experimental Results

| Model | Accuracy |
|---|---:|
| Logistic Regression | 100% |
| SVM | 100% |
| Random Forest | 91.67% |
| Extra Trees | 91.67% |

Original versus paraphrased text accuracy:
- Original: 100%
- Paraphrased: 75%

*These are preliminary results from a small held-out test set of 12 samples.*

## Technologies Used
- Python
- Google Colab
- GPT-2
- NLTK
- Scikit-learn
- Pandas
- BART
- Gradio

## Repository Structure
- `notebooks/` – Project implementation notebooks
- `data/` – Generated datasets and extracted features

## Limitations
- Small custom-generated dataset.
- Limited number of prompts.
- Handcrafted linguistic features.
- Paraphrasing may alter or destroy hidden information.
- Further testing on larger independent datasets is required.

## Authors
Add your name and team members here.

## Academic Project
Developed as part of the academic coursework in Natural Language Processing and Advanced Machine Learning.
