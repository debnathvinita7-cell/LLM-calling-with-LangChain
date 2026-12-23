# Insurance Premium Prediction API

A FastAPI application that predicts the insurance premium category of a customer using a trained machine learning model.

## Features

- REST API built with FastAPI
- Input validation with Pydantic schemas
- Pre-trained ML model loaded from a pickle file
- City tier mapping for location-based features
- Docker support

## Project Structure

```
insurance-premium-prediction/
├── app.py                         # FastAPI application
├── config/
│   └── city_tier.py               # City tier configuration
├── model/
│   ├── model1.pkl                 # Trained ML model
│   └── predict.py                 # Prediction logic
├── schema/
│   ├── user_input.py              # Request schema
│   └── prediction_response.py     # Response schema
├── Dockerfile
├── requirements.txt
└── README.md
```

## Installation

1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```

2. Create and activate a virtual environment

```bash
python -m venv myenv
myenv\Scripts\activate
```

3. Install the dependencies

```bash
pip install -r requirements.txt
```

## Run the App

```bash
uvicorn app:app --reload
```

The API runs at `http://127.0.0.1:8000`.

Interactive API docs (Swagger UI) are available at `http://127.0.0.1:8000/docs`.

## Run with Docker

```bash
docker build -t insurance-premium-api .
docker run -p 8000:8000 insurance-premium-api
```

## API Usage

Send a `POST` request to `/predict` with the customer details as JSON. The exact input fields are defined in `schema/user_input.py`.

The response contains the predicted premium category, as defined in `schema/prediction_response.py`.

## Tech Stack

- Python
- FastAPI
- Pydantic
- scikit-learn
- Uvicorn
- Docker
