# Customer Sentiment Analyzer

A Python project that turns customer support audio or transcripts into sentiment, emotion, and topic insights. It includes a command-line interface and a Streamlit dashboard.

> **Project provenance:** This codebase is adapted from the public upstream repository [Customer-Sentiment-analyzer](https://github.com/zenUnicorn/Customer-Sentiment-analyzer). Keep upstream attribution and any applicable notices when sharing or publishing it. The downloaded source did not include a `LICENSE` file, so do not describe it as MIT-licensed or assume the upstream code is cleared for reuse. Check the upstream repository for current licensing or obtain permission before redistributing.

## What it does

1. **Transcribes audio** with OpenAI Whisper running on your computer.
2. **Scores sentiment** as positive, neutral, or negative with a Hugging Face RoBERTa model.
3. **Detects emotion** and groups predictions into frustration, satisfaction, urgency, and neutral.
4. **Extracts topics** from a batch of transcripts with BERTopic when enough documents are available.
5. **Displays and saves results** through a Streamlit dashboard and JSON output files.

The app does not call the OpenAI API and needs no API key. The first run downloads the selected machine learning models from their model hosts; after those downloads, inference runs locally. Keep real customer recordings and generated results private.

## Requirements

- Python 3.10 or 3.11 recommended
- FFmpeg available on `PATH` for audio transcription
- Several GB of free disk space and memory for the machine learning dependencies and models

## Setup

Run these commands from the repository root.

### Windows PowerShell

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell blocks activation, use `\.venv\Scripts\python.exe` in place of `python` for the commands below.

### macOS or Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Install FFmpeg separately:

- Windows: install an FFmpeg build and add its `bin` folder to `PATH`.
- macOS: `brew install ffmpeg`
- Ubuntu/Debian: `sudo apt install ffmpeg`

Check the installation with `ffmpeg -version` and `python --version`.

## Run it

### Analyze a sample transcript

```bash
python main.py --transcript data/transcripts/sample_call_billing_positive.json
```

The first run downloads the NLP models. The sample transcript contains synthetic dialogue and placeholder identifiers.

### Analyze audio

```bash
python main.py --audio path/to/call.wav
```

Supported extensions are `.mp3`, `.wav`, `.m4a`, `.flac`, `.ogg`, and `.webm`.

### Process a folder

```bash
python main.py --batch data/audio/
```

Put your own audio or transcript JSON files in the folder. Results are written under `data/results/`; generated transcripts are written under `data/transcripts/`.

### Open the dashboard

```bash
python main.py --dashboard
```

Open [http://localhost:8501](http://localhost:8501). You can also launch it directly with `streamlit run src/dashboard/app.py`.

### Run the text demo

```bash
python main.py --demo
```

The demo uses the sentiment and emotion models, so its first run also downloads those models.

## How the project works

```text
Audio or transcript JSON
        ↓
Whisper transcription (audio only)
        ↓
Segment-level sentiment and emotion analysis
        ↓
Batch topic extraction (when enabled and enough transcripts exist)
        ↓
JSON results and Streamlit visualizations
```

`main.py` handles command-line options. `src/pipeline/processor.py` coordinates the stages; `src/transcription/` handles Whisper and transcript files; `src/analysis/` contains sentiment, emotion, and topic models; and `src/dashboard/app.py` renders the dashboard. `config.py` centralizes model names, paths, and settings. `tests/` contains unit tests.

## Repository layout

```text
.
├── article/                 # Technical walkthrough
├── data/transcripts/        # Synthetic example transcripts
├── src/
│   ├── analysis/            # Sentiment, emotion, topic extraction
│   ├── dashboard/           # Streamlit application
│   ├── pipeline/            # End-to-end orchestration
│   └── transcription/       # Audio transcription
├── tests/                   # Unit tests
├── config.py
├── main.py
└── requirements.txt
```

## Troubleshooting

- **`ffmpeg` not found:** install FFmpeg, add it to `PATH`, then restart the terminal.
- **Slow first run:** model files are downloaded once; Whisper and transformer models can be large.
- **Memory problems:** try a smaller Whisper model by passing `whisper_model="tiny"` or `"base"` when constructing `CallAnalysisPipeline`.
- **No topics in a small batch:** topic extraction needs a larger collection; the pipeline skips it for fewer than five transcripts.
- **Import or dependency errors:** use a fresh virtual environment with Python 3.10 or 3.11 and reinstall `requirements.txt`.

## Publishing your own version

This workspace appears to be a source archive rather than a Git clone: it has no `.git` directory or configured remote. Create a repository on your GitHub account only after checking the upstream license/permission. Then, from this folder, initialize Git and push to the URL GitHub gives you:

```bash
git init
git add .
git commit -m "Prepare customer sentiment analyzer project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

Replace `YOUR_USERNAME` and `YOUR_REPOSITORY`. Sign in with GitHub when prompted (GitHub CLI `gh auth login` is another option). If you already created a true GitHub fork, use its clone URL as `origin` instead. For a resume, clearly describe your own changes and contributions; do not present inherited code as entirely your own.

## Credits

This project uses OpenAI Whisper, Hugging Face Transformers and pretrained models, BERTopic, Streamlit, and Plotly. See the upstream repository and each dependency/model page for their authorship and license terms.
