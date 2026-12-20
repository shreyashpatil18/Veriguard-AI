# VeriGuard AI – TruthEngine | Streamlit Community Cloud Deployment Readiness

**Prepared Date:** 2026-12-20  
**Target Platform:** Streamlit Community Cloud (Linux / Debian, Python 3.11 recommended)  
**Entry Point:** `app.py` (from repository root)

---

## 1. Identified Deployment Problems & Fixes

| # | Problem Found | Risk on Streamlit Cloud | Fix Applied |
| :- | :--- | :--- | :--- |
| 1 | `core/config.py` only read `os.getenv` / `.env` — **no `st.secrets` support** | `OLOSTEP_API_KEY` & `GEMINI_API_KEY` set in Streamlit Cloud Secrets would be ignored | Added `_get_config_value()` checking OS env vars first, then `st.secrets` (safe fallback outside Streamlit). |
| 2 | **`requirements.txt` omitted explicit `numpy` and `Pillow`** and had unpinned major versions + dev-only `pytest` | Breaking major upgrades or missing imports on fresh cloud builds | Added explicit `numpy` & `Pillow`, added upper-bound version constraints for Python 3.11 compatibility, and split `pytest` into `requirements-dev.txt`. |
| 3 | **Missing `packages.txt`** | `pytesseract` fails to invoke `tesseract` binary on Debian/Ubuntu cloud containers | Created `packages.txt` with `tesseract-ocr`, `tesseract-ocr-eng`, and `libglib2.0-0`. |
| 4 | **Missing `.gitignore`** | Risk of committing `.env`, `.streamlit/secrets.toml`, `data/` SQLite DB, FAISS indexes, and `__pycache__/` | Created comprehensive `.gitignore` excluding secrets, venvs, caches, uploads, DBs, and local indexes. |
| 5 | **Missing `.streamlit/secrets.toml.example`** | Unclear secret format for Streamlit Cloud Settings UI | Created `.streamlit/secrets.toml.example` (no real keys). |
| 6 | **`.streamlit/config.toml` missing upload limit / `runOnSave`** | Cloud mismatch with backend `25 MB` PDF guard | Added `maxUploadSize = 25` and `runOnSave = false` (preserving existing light theme and `#000000` text setting). |
| 7 | **No Windows-specific paths or `localhost` API calls found** | — | Verified via AST scan: **0** Windows paths, **0** `localhost` API endpoints, **0** Linux case-sensitive import mismatches. |

---

## 2. Files Created / Modified

- **Created:** [packages.txt](packages.txt), [.gitignore](.gitignore), [requirements-dev.txt](requirements-dev.txt), [.streamlit/secrets.toml.example](.streamlit/secrets.toml.example), [DEPLOYMENT_READINESS.md](DEPLOYMENT_READINESS.md)
- **Modified:** [core/config.py](core/config.py), [requirements.txt](requirements.txt), [.streamlit/config.toml](.streamlit/config.toml)

No application UI layout, backend logic, or existing features were deleted or redesigned.

---

## 3. Dependency Changes (`requirements.txt`)

- **Frontend:** `streamlit>=1.40.0,<2.0.0`, `plotly>=5.24.0,<8.0.0`, `pandas>=2.2.0,<4.0.0`, `numpy>=1.26.0,<3.0.0`, `Pillow>=10.0.0,<14.0.0`
- **PDF & OCR:** `pymupdf>=1.24.0,<3.0.0`, `pypdf>=5.0.0,<8.0.0`, `pytesseract>=0.3.10,<1.0.0`
- **Vector Search & Workflow:** `faiss-cpu>=1.8.0,<2.0.0`, `langgraph>=0.2.0,<2.0.0`
- **Config & HTTP:** `python-dotenv>=1.0.0,<2.0.0`, `requests>=2.31.0,<3.0.0`
- **Moved to `requirements-dev.txt`:** `pytest>=8.0.0,<10.0.0`
- **Optional (not bundled to keep cloud RAM/build time fast):** `sentence-transformers` (large PyTorch download can exceed Streamlit Cloud free-tier memory), `google-genai`.

---

## 4. Required System Packages (`packages.txt`)

```text
tesseract-ocr
tesseract-ocr-eng
libglib2.0-0
```

---

## 5. Required Secrets (Streamlit Community Cloud → Settings → Secrets)

Paste the following TOML in **App Settings → Secrets** (fill in only the keys you use; never commit real keys to GitHub):

```toml
APP_ENV = "production"
DEMO_MODE = "false"
SUPPORT_EMAIL = ""

OLOSTEP_API_KEY = "your-olostep-api-key"
OLOSTEP_BASE_URL = "https://api.olostep.com/v1"

GEMINI_API_KEY = "your-gemini-api-key"
GEMINI_MODEL = "gemini-2.0-flash"
```

When a credential is missing, the application stays operational and reports **`Not Configured`** in **Settings → Connection Status** (and `NOT_CONFIGURED` from `integrations/olostep_client.py`).

---

## 6. Storage & Persistence Notice (Critical for Streamlit Cloud)

All file paths are cross-platform relative paths (`pathlib.Path`):
- SQLite DB: `data/veriguard.db`
- Vector index & metadata sidecar: `data/faiss_index/`
- Uploaded PDFs: processed **in memory** (`file_bytes`) — no permanent upload directory assumed.

> **Important Cloud Limitation:** Streamlit Community Cloud uses an **ephemeral container filesystem**. Files written to `data/veriguard.db` and `data/faiss_index/` persist only while the container is alive and **reset on app reboot, sleep, or redeploy**. For durable multi-session persistence in production, attach an external database (e.g., **Supabase / Neon Postgres**) and external object/vector storage (e.g., **S3 / Qdrant / Pinecone**).

---

## 7. Step-by-Step Streamlit Community Cloud Deployment Instructions

1. Push this repository (including `app.py`, `requirements.txt`, `packages.txt`, `.gitignore`, `.streamlit/config.toml`, `assets/`, `ui/`, `core/`, `agents/`, `database/`, `integrations/`) to GitHub. Verify `.env`, `.streamlit/secrets.toml`, and `data/` are **not** committed.
2. Go to [https://share.streamlit.io](https://share.streamlit.io) → **Create app** → select your GitHub repository & branch.
3. Set **Main file path:** `app.py`.
4. Open **Advanced settings** → choose **Python 3.11** (best prebuilt wheel compatibility for `faiss-cpu`, `pymupdf`, and `numpy`).
5. Paste your TOML keys into **Secrets** (Section 5 above) → click **Save** → **Deploy**.
6. Wait for `packages.txt` (apt) and `requirements.txt` (pip) installation to complete. Open **Settings → System Health** inside the deployed app to confirm live status of SQLite, PyMuPDF, FAISS, Tesseract OCR, and optional API keys.

---

## 8. Local Verification Performed (Honest Status)

- `python -m compileall -q .`: **PASSED** (exit code 0).
- `python -m pytest tests/ -v`: **PASSED** (`64 passed in 14.83s`, 0 failures, 0 warnings).
- Local Streamlit server launch: verified on `http://localhost:8501`.
- **Clean Linux container / actual Streamlit Community Cloud deploy:** **NOT RUN** (cannot deploy directly to GitHub/Streamlit Cloud from this local shell).

---

## 9. Remaining Deployment Limitations

1. **Ephemeral cloud disk:** SQLite (`data/veriguard.db`) and vector index (`data/faiss_index/`) reset whenever Streamlit Cloud restarts or sleeps the container.
2. **No authentication / RBAC:** Anyone with the public app URL can access the workspace unless Streamlit Cloud private sharing or an auth layer is enabled.
3. **Optional API keys & neural embeddings:** `GEMINI_API_KEY` and `OLOSTEP_API_KEY` must be added in Secrets to enable live Gemini/Olostep; `sentence-transformers` is intentionally excluded from cloud `requirements.txt` to avoid exceeding free-tier memory.
4. **Local Windows host vs Linux cloud:** On this Windows machine, `_swigfaiss.pyd` is blocked by Windows Application Control (NumPy fallback active), whereas Debian Linux on Streamlit Cloud installs `faiss-cpu` cleanly.
