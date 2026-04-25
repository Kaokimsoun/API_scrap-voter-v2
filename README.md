# Voter NID Lookup API

## Description

The **Voter NID Lookup API** is a FastAPI backend service for searching Cambodian voter information by National ID (NID).

It uses a **cache-first architecture**: the API checks a local SQLite database first and only scrapes the NEC website with Selenium if the requested records are missing. New data is saved locally so repeated queries are faster.

## Technologies

- FastAPI
- SQLite
- Selenium
- Pydantic

## Features

- Search single or multiple NIDs
- Cache results in SQLite
- Selenium fallback when data is missing
- Save new results locally for reuse
- Return structured JSON responses

## Project Structure

```
project/
│
├── main.py             # FastAPI app
├── db.py               # SQLite database logic
├── test_and_scrap.py   # CLI search/test script
├── schema.sql          # Database schema
├── voters.db           # Local SQLite database
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
```

## Setup

### 1. Create and activate a virtual environment

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

Mac/Linux:

```bash
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Initialize the database

```bash
sqlite3 voters.db
.read schema.sql
```

Or from inside sqlite3:

```sql
.open voters.db
.read schema.sql
```

### 4. Run the API

```bash
uvicorn main:app --reload
```

Open the API docs:

```text
http://127.0.0.1:8000/docs
```

## API Endpoints

### Health check

```http
GET /
```

Response example:

```json
{
  "message": "Voter NID API is running",
  "endpoint": "/api/search-nid"
}
```

### Search multiple NIDs

```http
POST /api/search-nid
```

Request body:

```json
{
  "nids": ["051491501", "123456789"]
}
```

### Search a single NID

```http
POST /search
```

Request body:

```json
{
  "nid": "051491501"
}
```

## CLI Testing

Run the CLI test script:

```bash
python test_and_scrap.py
```

Example input:

```text
Enter NID(s), separated by commas: 051491501
```

## How it works

1. The API receives one or more NIDs.
2. It checks the local SQLite cache.
3. If data exists, it returns cached results.
4. If data is missing, it launches Selenium to scrape the NEC website.
5. New records are inserted into SQLite.
6. The API returns the combined results.

## Architecture

```
┌─────────────────┐
│   API Request   │
│ (Client / CLI)  │
└────────┬────────┘
         │
    ┌────▼─────┐
    │ FastAPI  │
    └────┬─────┘
         │
    ┌────▼──────────────┐
    │ Check Database    │
    │ (SQLite Cache)    │
    └────┬───────┬──────┘
         │       │
   Cache Hit   Cache Miss
         │       │
         │       ▼
         │  ┌───────────────┐
         │  │ Selenium      │
         │  │ Scraper       │
         │  └──────┬────────┘
         │         │
         │         ▼
         │  ┌───────────────┐
         │  │ NEC Website   │
         │  │ (External)    │
         │  └──────┬────────┘
         │         │
         │         ▼
         │  ┌───────────────┐
         │  │ Parsed Data   │
         │  └──────┬────────┘
         │         │
         │         ▼
         │  ┌───────────────┐
         │  │ Save to DB    │
         │  │ (SQLite)      │
                        ┌────────────────┐
                        │ Return Response│
                        │ (JSON Output)  │
                        └────────────────┘
```
