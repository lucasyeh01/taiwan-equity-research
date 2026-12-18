# Taiwan Equity Research Dashboard

## Project Overview

A prototype for exploring Taiwanese equities alongside financial news. The web service and offline forecasting experiments can be inspected separately.

## Features

- Browse market and sentiment information.
- Stream responses and manage sessions through FastAPI.
- Compare recurrent models with and without market regime inputs.

## Tech Stack

Python, FastAPI, PyTorch, Transformers, pandas, React, TypeScript and Vite.

## Project Structure

api_server.py exposes HTTP routes. data_fetch.py and sentiment_analysis.py handle retrieval and scoring. experiments/ contains training and backtesting. web/src/ contains the client.

## Installation and Usage

    python -m pip install -r requirements.txt
    python -m uvicorn api_server:app --host 127.0.0.1 --port 8000

Check /api/health. In a separate terminal, run npm install followed by npm run dev in web/. Live services may require network access, model downloads and personal credentials. Keep the prototype local.

## Methodology and Architecture

The pipeline builds sequences from market indicators. The model module implements a baseline LSTM, a regime embedding model and a switching model. The application can fall back to keyword sentiment.

## Results

Historical data, credentials, sessions and weights are excluded. No replicated returns or forecasting accuracy are claimed.

A CPU smoke test of TimeSeriesLSTM with a synthetic 2 × 12 × 4 tensor returned two finite outputs. This tests the forward pass only.

## My Contributions

I prepared the financial data, trained forecasting models and evaluated model performance. The dashboard is presented as part of the team project.

The matching TypeScript source passed a no-emit type check. A CPU smoke test of TimeSeriesLSTM with a synthetic 2 × 12 × 4 tensor returned two finite outputs. This tests the forward pass only.
