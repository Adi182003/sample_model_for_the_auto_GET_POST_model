# Local File Processor API (No Azure)

This FastAPI project allows you to:

- Upload a file (`/upload-input/`)
- Run a simple "validation" step by copying it to outputs (`/run-validation/{filename}`)
- Download the processed file (`/download-output/{filename}`)

## Setup Instructions


1. Create a virtual environment:

```bash
python -m venv venv
venv\Scripts\activate  # On Windows
source venv/bin/activate  # On Unix/Mac
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the server:

```bash
uvicorn main:app --reload
```

## Folder Structure

- `uploads/` – Stores input files
- `outputs/` – Stores processed files

## API Endpoints

- `POST /upload-input/`
- `GET /run-validation/{filename}`
- `GET /download-output/{filename}`
