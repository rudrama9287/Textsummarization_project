# Text Summarizer

A web app that summarizes text using Facebook's BART-large-CNN model. Supports three input types:

- **Plain text** — paste text directly
- **PDF upload** — text is extracted automatically
- **URL** — text is scraped from the page's paragraphs

Built with Flask (backend) + HTML/CSS/JS (frontend), powered by Hugging Face `transformers`.

## Tech Stack

- **Backend:** Flask
- **Summarization model:** `facebook/bart-large-cnn` (Hugging Face Transformers)
- **PDF parsing:** PyMuPDF (`fitz`)
- **Web scraping:** Requests + BeautifulSoup
- **Frontend:** Plain HTML/CSS/JS

## Prerequisites

- Python 3.9+
- [uv](https://docs.astral.sh/uv/getting-started/installation/) package manager
- ~4GB free disk space and RAM (for the BART model)
- Internet connection (first run downloads the model, ~1.6GB, from Hugging Face)

## Setup & Run

1. **Clone the repo**
   ```bash
   git clone https://github.com/rudrama9287/Textsummarization_project.git
   cd Textsummarization_project
   ```

2. **Install `uv`** (skip if already installed)
   ```bash
   # macOS / Linux
   curl -LsSf https://astral.sh/uv/install.sh | sh

   # Windows (PowerShell)
   powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```

3. **Create the virtual environment and install dependencies**
   ```bash
   uv venv
   uv pip install -r requirements.txt
   ```

4. **Run the app**
   ```bash
   uv run app.py
   ```
   The first run will download the BART model from Hugging Face — this can take a few minutes depending on your connection.

5. **Open the app**
   - About page: [http://127.0.0.1:5000/](http://127.0.0.1:5000/)
   - Summarizer: [http://127.0.0.1:5000/summarize](http://127.0.0.1:5000/summarize)

## Project Structure

```
.
├── app.py              # Flask backend + summarization logic
├── requirements.txt    # Python dependencies
├── about.html           # About page
├── summarize.html       # Summarizer page
├── styles.css            # Shared styles
├── script.js             # Frontend logic (form handling, API calls)
└── models/bart-large-cnn/  # (optional) local model cache dir, unused by default
```

## Notes

- By default, the app downloads the model from the Hugging Face Hub (`facebook/bart-large-cnn`) rather than loading it from `models/bart-large-cnn/`. To use a local copy instead, download the model into that folder and uncomment the local-load lines in `app.py`.
- The app runs in Flask debug mode by default (`app.run(debug=True)`) — fine for local use, but disable debug mode before deploying anywhere public.
