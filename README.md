# Verdiqt

Verdiqt is an AI-assisted product recommendation web application for the Indian market. It asks a short series of questions, identifies a product category and budget, and ranks products from a local catalog using feature matching, price fit, and review sentiment.

The project has a Next.js frontend and a FastAPI backend. It is designed as a demo application and uses a curated JSON catalog rather than live marketplace APIs.

## Features

- Conversational product discovery powered by Groq
- Support for security cameras, laptops, smartphones, headphones, and smartwatches
- Side-by-side pricing for Amazon, Flipkart, and Croma
- Product ranking by feature match, budget fit, and review trust
- Review sentiment analysis with a Hugging Face Transformers model
- Top-five recommendations with a plain-language summary

## Tech Stack

- **Frontend:** Next.js 14, React 18, TypeScript, Tailwind CSS
- **Backend:** Python, FastAPI, Uvicorn
- **AI:** Groq API for conversation and profile extraction
- **Sentiment:** Hugging Face Transformers and PyTorch
- **Data:** Curated static catalog in `backend/products.json`

## Project Structure

```text
backend/
  main.py           FastAPI application and API routes
  groq_engine.py    Groq conversation and profile extraction
  scorer.py         Product scoring and ranking
  sentiment.py      Review sentiment and trust scoring
  scraper.py        Placeholder for future live-price enrichment
  products.json     Curated demo product catalog
frontend/
  app/page.tsx      Main chat and recommendations interface
  app/globals.css   Global and Tailwind styles
```

## Prerequisites

- Python 3.10 or newer
- Node.js 18 or newer
- npm
- A [Groq API key](https://console.groq.com/)

## Setup

Clone the repository and install both applications:

```bash
git clone https://github.com/Abenanthan/Verdiqt.git
cd Verdiqt
```

### Backend

Create and activate a Python virtual environment:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Set your Groq API key:

```bash
export GROQ_API_KEY="your_api_key"
```

Start the API:

```bash
uvicorn main:app --reload --port 8000
```

The backend is available at `http://localhost:8000`. Interactive API documentation is available at `http://localhost:8000/docs`.

### Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000`.

The frontend is configured to call `http://localhost:8000`. To use a different backend URL, update the `API` constant in `frontend/app/page.tsx`.

## How It Works

1. The frontend starts a conversational recommendation flow.
2. The backend sends the conversation to Groq and asks for one question at a time.
3. Groq extracts a structured profile containing category, budget, features, and use case.
4. The backend filters and ranks the products in `backend/products.json`.
5. The frontend displays the top matches, prices, scores, and marketplace links.

The ranking uses a weighted score:

- 50% feature match
- 30% price fit
- 20% review sentiment trust

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/` | API status |
| `GET` | `/health` | Health check and catalog size |
| `GET` | `/products` | Full product catalog |
| `POST` | `/chat` | Continue the conversational profile flow |
| `POST` | `/recommend` | Score and rank products from a profile |

Example recommendation request:

```json
{
  "profile": {
    "category": "laptop",
    "budget": 60000,
    "features": ["16gb ram", "ssd"],
    "use_case": "office"
  }
}
```

## Notes

- Product availability and prices in the JSON catalog are static demo data.
- `scraper.py` is a stub; live scraping and price enrichment are not enabled.
- The first sentiment-scored request downloads the `cardiffnlp/twitter-roberta-base-sentiment-latest` model from Hugging Face.
- The backend currently allows all CORS origins for local development.
