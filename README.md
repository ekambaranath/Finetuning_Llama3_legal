# LLaMA 3.2-1B Legal Fine-tuning

## Overview
Fine-tuned LLaMA 3.2-1B on legal text using LoRA.

## Dataset
LexGLUE (EurLex) — 5000 samples

## Method
- LoRA (r=16, alpha=32)
- Only 0.14% parameters trained (1.7M / 1.24B)
- Trained on Kaggle T4 x2 (~90 minutes)

## Results
| Metric | Score |
|--------|-------|
| ROUGE-1 | 0.4752 |
| ROUGE-2 | 0.2260 |
| ROUGE-L | 0.3222 |
| BERTScore F1 | 0.8762 |

## Model
- Base: meta-llama/Llama-3.2-1B
- Fine-tuned on: European legal documents
- Final Train Loss: 1.059
- Final Val Loss: 1.064
