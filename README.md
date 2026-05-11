# DeepCrack - Password Strength Analyzer

DeepCrack is a machine learning-based tool that evaluates password strength using a Random Forest classifier. It generates a synthetic dataset of realistic passwords, extracts security-related features, and provides real-time feedback with strength scoring and estimated crack time.

## Features

- Realistic password dataset generation (weak, medium, strong)
- Advanced feature extraction (length, character diversity, entropy, keyboard patterns, dictionary words, repeats)
- Random Forest classification with ~95%+ accuracy
- Interactive Jupyter notebook widget with visual strength meter
- Unique feedback system with contextual messages

## Requirements

Install the dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn ipywidgets