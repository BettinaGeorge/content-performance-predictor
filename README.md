# Content Performance Prediction System

## Overview
This project builds an applied machine learning system to predict short-form content performance at two stages:
1. Pre-upload, using creator-controlled features
2. Early-lifecycle, using early engagement signals

The system is designed to support integration into a creator-facing content analytics dashboard.

## Project Structure
- `data/raw/`: Original dataset
- `notebooks/`: Exploratory analysis and modeling
- `reports/`: Exported analysis artifacts (HTML/PDF)

## Modeling Highlights
- Exploratory data analysis on highly skewed content performance data
- Feature engineering across creative, timing, and engagement signals
- Imbalance-aware classification models (logistic regression, tree-based methods)
- Emphasis on interpretability and real-world usability over benchmark performance

## Status
Ongoing — models are being refined for integration into a content analytics dashboard.

Related Project:
- Content Analytics Dashboard: https://github.com/yourusername/content-analytics-dashboard
