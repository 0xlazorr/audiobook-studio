# audiobook-studio

Web application that converts uploaded text, PDF, EPUB, and DOCX files into narrated MP3 audiobooks with real-time WebSocket progress updates.

## Setup

1. Install dependencies:
   ```bash
   python3 -m venv venv
   ./venv/bin/pip install -r requirements.txt
   ```
2. Start the server:
   ```bash
   uvicorn app.main:app --host 127.0.0.1 --port 8000
   ```
3. Open `http://127.0.0.1:8000`.

## Configuration

Environment variables defined in [`app/config.py`](./app/config.py):

- `PORT`: HTTP server port (default `8000`).
- `MAX_UPLOAD_SIZE_MB`: Maximum upload size in MB (default `50`).
- `FILE_RETENTION_HOURS`: Retention window before temporary uploads and audio are pruned (default `2`).
- `CLEANUP_INTERVAL_MINUTES`: Background cleanup interval (default `30`).

## Docker

```bash
docker build -t audiobook-studio .
docker run -p 8000:8000 audiobook-studio
```

Serverless entry points are also configured in [`vercel.json`](./vercel.json) and [`api/index.py`](./api/index.py).
