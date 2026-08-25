# Hotel Review Authenticity Flagger

**Author:** Richard Jesu Daniel R  
**Course:** IL3064 - AI & Machine Learning  
**Project Type:** NLP Capstone Project

## Problem
Specific reviews contain concrete details about facilities, staff interactions, services, amenities, locations, or events. Generic reviews contain broad praise or complaints without supporting details.

## Data & Preprocessing
- Lowercasing
- Punctuation removal
- Stopword removal
- Preserved the word "not"
- Tokenization

## Approach & Modeling
A rule-based specificity score was developed using hotel-related features such as rooms, staff, amenities, services, and locations.

## Results & Honest Evaluation
The approach successfully identified many generic reviews but may misclassify short informative reviews or long vague reviews.

## What I'd Do Differently at Scale
Use transformer-based NLP models such as BERT, automate labeling, and use cloud-based processing.

## Tools & Technologies
- Python
- Pandas
- NumPy
- NLTK
- Jupyter Notebook

## Repository
hotel-review-authenticity-flagger
