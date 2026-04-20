# An Integrated NLP Framework for Stance-Aware Fake News Detection Using Transformer and Hybrid Deep Learning Models

## Overview
A two-stage NLP framework combining stance detection and fake news classification using transformer and hybrid models.

## Architecture

### Stage 1: Stance Detection
- DistilBERT + BiGRU
- Classes: Agree, Disagree, Discuss, Unrelated

### Stage 2: Fake News Detection
- TF-IDF + Logistic Regression  
- Fine-tuned DistilBERT  

##  Results
- Stance detection accuracy: ~97%  
- Fake news detection accuracy: ~96%  
- Combined system accuracy: ~95%  

## Tech Stack
- Python  
- TensorFlow  
- Transformers (HuggingFace)  
- Scikit-learn  

## Key Insight
Adding stance awareness improves contextual understanding and classification accuracy.

## Future Work
- Multimodal fake news detection  
- Cross-lingual models  
