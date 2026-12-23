# Phishing URL Detector

## Goal
A web app where a user pastes a URL and gets a verdict (safe / suspicious / phishing),
a confidence score, and the top reasons the URL was flagged.

## Tech stack
- frontend: React (Vite), plain JavaScript
- backend: Node.js + Express + MongoDB (Mongoose)
- ml-service: Python, FastAPI, scikit-learn / XGBoost, joblib

## Architecture
React -> Express API -> FastAPI ML service -> returns prediction
Express saves each scan result in MongoDB.

## Folder structure
- /frontend    React frontend
- /backend     Express backend
- /ml-service  Python model + FastAPI app

## Features (in build order)
1. ML model: URL feature extraction, training, evaluation (precision/recall)
2. FastAPI: POST /predict returns verdict, confidence, reasons
3. Express: POST /api/scan, GET /api/history
4. React: URL input, result card, history table
5. Deployment + README with metrics and screenshots

## Current status
Step 0: project setup