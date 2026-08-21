# Named Entity Recognition (NER) System

## AI Internship - Project 21

### Project Overview

This project implements a Named Entity Recognition (NER) system using a pretrained BERT-based Transformer model from Hugging Face.

The system identifies named entities such as:

- Person (PER)
- Organization (ORG)
- Location (LOC)

It also displays confidence scores for detected entities.

## Model

- Model: dbmdz/bert-large-cased-finetuned-conll03-english
- Framework: Hugging Face Transformers
- Backend: PyTorch
- Task: Named Entity Recognition

## Features

- Pretrained Transformer NER model
- Entity extraction from text
- Person, Organization and Location detection
- Confidence scores
- Multiple entity handling
- Custom text testing
- CSV output of extracted entities

## Example

Input:
Elon Musk founded Tesla in California in 2003.

Output:

- Elon Musk -> PER
- Tesla -> ORG
- California -> LOC

## Methodology

1. Load the pretrained BERT NER model.
2. Create a Hugging Face NER pipeline.
3. Provide text input.
4. Extract named entities.
5. Display entity labels and confidence scores.
6. Save extracted entities to CSV.

## Files

- Project_21_NER_Transformer.ipynb
- ner_results.csv
- requirements.txt
- README.md

## Installation

pip install -r requirements.txt

## Conclusion

The project successfully demonstrates Transformer-based Named Entity Recognition using a pretrained BERT model. The system can identify multiple entities from text and provide their corresponding labels and confidence scores.
