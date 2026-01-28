---
title: Car Price Predictor
emoji: 🚗
colorFrom: blue
colorTo: indigo
sdk: docker
app_port: 7860
pinned: false
---

# Car Price Prediction — Streamlit UI

A Streamlit app that calls a car price prediction API. Enter car details (company, year, fuel, mileage, etc.) and get a price prediction.

## Usage

1. **API URL** & **API Key**: Set in the sidebar (defaults point to the demo API).
2. **Login** (optional): Use if your API requires auth. Token is stored in session.
3. Fill **Car features** and **Technical specs**, then click **Predict Price**.

## Environment variables (optional)

- `API_URL` — Base URL of the prediction API (default: Render demo API).
- `API_KEY` — API key sent in the `api-key` header.

On Hugging Face Spaces, set these under **Settings → Repository secrets** if you use a custom API.

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```
