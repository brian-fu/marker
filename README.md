# Marker

Marker is a Hack the 6ix project for studying with connected course materials. Upload a worksheet, notes PDF, or lecture video, then select a problem on the worksheet to find related material. The app also includes endpoints to generate study notes and practice questions.

## What is in this repository

- **Frontend:** Next.js 15, React 19, TypeScript, and Tailwind CSS. The landing page introduces Marker; the dashboard handles uploads; the workspace displays interactive worksheet pages and search results.
- **Backend:** Flask API for uploads, OCR, embedding search, video summaries, and PDF generation. Uploaded files and the FAISS index live in memory for the current server process.
- **External services:** Google Cloud Vision for OCR, Gemini and OpenAI for text generation, and Twelve Labs for video processing and embeddings.

This is a hackathon prototype. It requires credentials for the external services, downloads language models on first use, and does not persist uploads between backend restarts. The dashboard's “Login” and “Logout” links are navigation only; authentication is not implemented.

## Run locally

Use Python 3.11 and a current Node.js LTS release. Install Poppler (`brew install poppler` on macOS) so `pdf2image` can render PDFs. You will also need a Google Cloud service account with Vision API access and API keys for Gemini, OpenAI, and Twelve Labs.

1. Clone the repository and install backend dependencies:

   ```bash
   git clone https://github.com/brian-fu/marker.git
   cd marker
   python3.11 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. Copy `.env.example` to `.env`, fill in the API keys and Twelve Labs `INDEX_ID`, and set `GOOGLE_APPLICATION_CREDENTIALS` to the absolute path of your service account JSON. Keep credentials out of Git.

3. Start the API from the backend directory:

   ```bash
   cd backend
   python app.py
   ```

4. In another terminal, start the frontend:

   ```bash
   cd frontend
   npm ci
   npm run dev
   ```

Open [http://localhost:3000](http://localhost:3000). The frontend expects the API at `http://localhost:5099`.

## Workflow

1. Upload a PDF or PNG worksheet from the dashboard. Worksheets are limited to five PDF pages.
2. Upload a notes PDF or MP4 lecture video. Processing calls the configured external services and may take time.
3. Open a worksheet in the workspace and select a text region to search the indexed materials.

The API also exposes `POST /generate_notes/<file_id>` and `POST /generate_practice_questions/<file_id>` for uploaded content. These routes are prototype features and are not currently wired into the dashboard.

## Development checks

```bash
cd frontend
npm run lint
npm run build

cd ..
python -m compileall -q backend
```

## Security note

An API key was previously committed in a backend example. Removing it from the current source does not remove it from Git history. Rotate that Twelve Labs key before using this repository or publishing further work.
