# Event Causality Identification with Synthetic Control for Natural Language

This repository contains the replication study and work from the Master’s thesis by Klodian Dervishi at the University of Milano-Bicocca. The project proposes a framework to identify causal relationships between events in text using the Rubin Causal Model (RCM) and Synthetic Control methods.

## Project Overview

The goal is to distinguish true causality from simple correlation in text. Large Language Models (LLMs) can recognize patterns but often miss causal relationships. This project builds on Wang et al. (2024) by creating a "counterfactual twin" for a treatment event to see if an outcome still occurs, determining causality.

## Key Components

- **Noncontemporary Control Group Retrieval:** Finds relevant historical event sequences from a large corpus (TinyStories) using BM25 and semantic filtering with LLMs.  
- **Control Unit Synthesis:** Combines retrieved sequences in embedding space with Ridge regression and converts them back into text using Vec2Text.  
- **Causal Estimand Estimation:** Measures the likelihood of an outcome under intervention to label events as CAUSE or NOT CAUSE.  

## Methodology

- **Data Processing:** Events are anonymized (e.g., "Timmy" → "a boy") and summarized chronologically using LLM prompts.  
- **Similarity Measurement:** Uses cosine similarity and LLM-based semantic comparison to find matching sequences.  
- **Models:** LLaMA 3.1 (8b) for summarization, anonymization, and similarity; sentence-transformers/gtr-l5-base for embeddings; Vec2Text for text reconstruction.  

## Results

Evaluated on the COPES-hard benchmark:

| Metric | LLaMA 3.1 |
|--------|-----------|
| Precision | 0.551  |
| Recall    | 0.659  |
| F1 Score  | 0.600  |

**Key Observations:**  
- The method improves precision at the expense of recall, boosting overall F1 score.  
- Rescaling embeddings produces more coherent text reconstructions.  
- LLM hallucinations sometimes improve prediction but reduce interpretability.  

## Future Work

- Move from embedding aggregation to direct outcome generation with LLMs to reduce reconstruction artifacts and improve narrative coherence.

## Acknowledgments

This work was supported by computational resources from hpc-ReGAInS@DISCo, a MUR Department of Excellence Project at the University of Milan-Bicocca.
