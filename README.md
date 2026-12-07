# Group - 18

# Project Description

The goal of this project to classify the state of the patient mental health based on the text they post on social media using a suitable dataset and a pre-trained model. This project is not for actual mental health diagnosis and only for to assist in studying data science and sentiment analysis. For actual mental health diagnosis, please consult with the professionals.

# Dataset Description

This dataset contains short, user‑generated texts labeled for 4‑class mental health classification: Suicidal, Depression, Anxiety, and Normal. It is a derived dataset created by combining and cleaning three public mental‑health corpora, then re‑labeling them into a unified 4‑class scheme and exporting CSV files suitable for both classical ML and modern NLP models.

## Source

https://huggingface.co/datasets/ourafla/Mental-Health_Text-Classification_Dataset
# Model Description
Name - MentalHealthBERT

This model is the fine-tuned version of the mental/mental-bert-base-uncased  model. This model classify text into four categories


1.   Anxiety
2.   Depression
3.   Normal
4.   Suicidal

The model is fit for this project because it is already fine-tuned on the train split of the data set and has the label for it.

## Source

https://huggingface.co/ourafla/mental-health-bert-finetuned


## AI Use Disclosure

Google Gemini 3.5 Flash is used to assist with code generation and debugging. All AI-generated output were reviewed and modified when necessary by the author. The author retain responsbility of the final code, analysis, interpretation of results and conclusion presented in this project.


## How to run the code

Upload the ipynb to GoogleColab and run with GPU runtime

