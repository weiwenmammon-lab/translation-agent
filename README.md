# Local Document Translator

Local-first Streamlit app for translating PDF, DOCX, and TXT files with OpenAI-compatible APIs.

## Current capabilities

- Upload input: `.pdf`, `.docx`, `.txt`
- Configure translation: API key, base URL, model, source and target language
- Extraction preview before translation:
  - text blocks
  - table blocks
- Table extraction:
  - PDF: multi-strategy `pdfplumber` extraction + fallbacks
  - DOCX: native table extraction with `python-docx`
- OCR fallback for scanned/image PDFs using Tesseract
- Real-time translation progress:
  - chunk counter
  - live chunk success/failure log
- Resume from checkpoint:
  - saves completed chunks
  - rerun continues from last successful chunk
- Output: translated `.docx` with optional bilingual mode
- Result preview in UI (translated paragraphs and tables) before download

## How OCR fallback works

OCR runs only for PDFs, and only when both are true:

- normal text extraction returns no content
- table extraction returns no content

When OCR is used, the app shows an OCR fallback notice and debug summary in the extraction preview.

## 1) macOS Intel setup (first target)

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
brew install tesseract
streamlit run app.py
```

## 2) Windows setup

PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
streamlit run app.py
```

CMD:

```cmd
python -m venv .venv
.venv\Scripts\activate.bat
pip install -r requirements.txt
streamlit run app.py
```

Install Tesseract on Windows and ensure `tesseract.exe` is available in `PATH`.

## Deploy on GitHub + Streamlit Cloud (BYOK)

Recommended for public deployment with user-provided keys:

1. Push code to GitHub (never commit any API key file)
2. Create Streamlit app from the GitHub repo
3. Keep app in BYOK mode (users enter their own key)
4. Privacy lock is enabled by default on Streamlit Cloud:
   - server disk persistence is forced OFF
   - checkpoint resume is forced OFF

Security notes for BYOK deployment:

- API keys are accepted at runtime and not persisted by the app.
- Debug output is redacted to hide API-token-like strings.
- For public apps, avoid server-side persistence of user documents/results unless required.
- Optional override (not recommended for public apps): set `PRIVACY_LOCK_MODE=0` to disable lock.

## Share with friends via Cloudflare Tunnel

You can run the app locally and expose it with a temporary public URL.

1. Install cloudflared

macOS:

```bash
brew install cloudflared
```

Windows (winget):

```powershell
winget install Cloudflare.cloudflared
```

2. Start app with access password

macOS/Linux:

```bash
export APP_PASSWORD="your-strong-password"
streamlit run app.py --server.address 0.0.0.0 --server.port 8501
```

Windows PowerShell:

```powershell
$env:APP_PASSWORD="your-strong-password"
streamlit run app.py --server.address 0.0.0.0 --server.port 8501
```

3. In a second terminal, start tunnel

```bash
cloudflared tunnel --url http://localhost:8501
```

4. Share the generated `https://...trycloudflare.com` URL and your app password.

Notes:

- `APP_PASSWORD` is checked in-memory and not written by the app.
- For stronger security, rotate password regularly and stop the tunnel when done.
- Tunnel URLs are temporary unless you configure a named tunnel with your domain.

## Using the app

1. Start app with `streamlit run app.py`
2. Upload document
3. Check extraction preview (text/tables)
4. Choose translation mode:
   - mock mode: local pipeline test only
   - live mode: real API translation
5. Keep `Resume from last saved progress` enabled for long files
6. Click `Translate`
7. Watch real-time progress and chunk logs
8. Review translated result preview and download output DOCX

## Checkpoint/resume behavior

- Checkpoints are stored in `outputs/checkpoints/`
- They are keyed by file content + model/base_url/languages
- If interrupted (timeout/network/reset), rerun with same settings to continue

## Project outputs

- Translated DOCX files: `outputs/`
- Checkpoint JSON files: `outputs/checkpoints/`

## Troubleshooting

- `Live API preflight failed`: verify API key, model, base URL, network, SSL
- `Connection reset by peer`: transient network issue; rerun with checkpoint resume enabled
- No tables in preview:
  - PDF: fallback extractors run automatically
  - DOCX: ensure table is a real Word table (not pasted image)
  - scanned image table: requires OCR path
- OCR returns little/no text:
  - verify Tesseract installation
  - verify language packs (Chinese if needed)

## Security

- API key is used in memory for requests and is not hardcoded in source.
- For public Streamlit Cloud deployments, prefer non-persistent mode to reduce data retention risk.
- Optional password gate for shared links: set `APP_PASSWORD`.