# FastAPI Week 4 – One-to-Many Database Relationships

This project demonstrates a one-to-many relationship between `Article` and `Comment` models using PostgreSQL and SQLAlchemy.

## Requirements

- Python 3.10+ (virtual environment recommended)
- PostgreSQL running on `localhost:5432`
- Database `fastapi_week4` created
- `.env` file with `DB_USER` and `DB_PASS`

## Installation

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment:

**Windows:**
```bash
.venv\Scripts\activate
```

**macOS/Linux:**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Database Setup

Create the PostgreSQL database:

```bash
psql -U postgres -c "CREATE DATABASE fastapi_week4;"
```

Create a `.env` file in the project root:

```env
DB_USER=postgres
DB_PASS=postgres
```

## Running the Application

```bash
python main.py
```

The application will:
1. Create the database tables (`articles`, `comments`)
2. Insert one sample article with two comments
3. Query and print the article with its related comments

**Note:** Each run inserts new records. Clear the tables before running if you need a clean state.

## Project Structure

- `models/article_comment_onetomany.py` – SQLAlchemy models (`Article`, `Comment`, `Base`)
- `main.py` – Database connection, table creation, sample data seeding, and queries
- `.env` – Database credentials (not tracked in Git)
- `requirements.txt` – Python dependencies

## Expected Output

```
DB_USER: postgres, DB_PASS: postgres
Article ID: 1, Number of Comments: 2
Comment ID: 1
Comment ID: 2
```
