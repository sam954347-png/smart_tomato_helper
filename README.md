# Smart Tomato Helper

Smart Tomato Helper is an AI-based assistant for tomato farming. It combines soil, weather, disease, fertilizer, and yield-related logic to help farmers make better cultivation decisions.

## Features

- Tomato disease prediction support
- Fertilizer recommendation logic
- Soil and crop suitability helpers
- Yield prediction modules
- Weather-aware recommendations
- PDF report generation
- Docker and dev container setup

## Project Structure

```text
app.py                         Main Streamlit application
data_manager.py                Data loading and helper utilities
disease_*.py                   Disease prediction modules
fertilizer_*.py                Fertilizer recommendation modules
soil_hybrid.py                 Soil-related prediction logic
yield_*.py                     Yield prediction modules
weather.py                     Weather helper logic
generate_pdf.py                PDF report generation
train_all.py                   Model training entry point
data/                          Small CSV datasets used by the app
```

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

## Docker

```bash
docker compose up --build
```

## Dataset and Model Files

Large tomato disease image datasets and trained model artifacts are intentionally not stored in this GitHub repository. Keep them locally or publish them separately using a dataset host, cloud storage, or Git LFS.

Ignored examples:

```text
data/Tomato Dataset/
models/
*.h5
*.joblib
*.pkl
```
