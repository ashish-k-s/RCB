# Rapid Course Builder (RCB)

**RCB** is a Streamlit app that uses LLMs and RAG to rapidly create technical training content.
It uses the raw documentation provided by the user and training topic or list of objectives to be coverend in the training.
Using this information it creates entire training draft ready to be published in the [Antora](https://antora.org/) asciidoc format.
It has a few additional features to support content creation. These feature include, generation of diagram, Audio transcript, Video generation, Video editing, etc.

NOTE: RCB can be used as starting point for any content project. All AI-generated output should be thoroughly reviewed by a human domain expert before use.

## Features

- **QuickCourse** - Turn learning objectives into a structured Antora/AsciiDoc course and publish it to GitHub. Also **translate** courses and generate **narration transcripts + audio** per page.
- **Image** - Generate architecture diagrams from text using D2 (diagram-as-a-code implementation).
- **Audio** - Curate transcripts and synthesize speech (Piper TTS or Gemini TTS).
- **Video** - Build narrated videos from PowerPoint slides + speaker notes.
- **Edit Video** - Trim, speed, freeze, dub, and join videos.
- **Chat** - RAG-backed Q&A over your uploaded documents. (UNDER DEVELOPMENT)


## Quick start

1. Create python virtual environment
```
python -m venv .venv
source .venv/bin/activate
```

2. Install Python dependencies
```
pip install -r requirements.txt
```

3. Install supporting system tools

4. Configure a .env file

5. Run the app
```
streamlit run "RCB Home.py"
```

## Configuration

Set these in a `.env` file:

| Variable | Purpose |
|---|---|
| `AUTH_TYPE` | `Keycloak` (SSO) or `placeholder` (simple login) |
| `DATA_DIR` | Base directory for per-user workspaces |
| `MAAS_API_KEY` / `MAAS_API_BASE` / `MAAS_MODEL_NAME` | OpenAI-compatible LLM endpoint |
| `GEMINI_API_KEY` | Google Gemini API key |
| `GITHUB_TOKEN` / `GITHUB_USER` / `GITHUB_ORG` / `TEMPLATE_REPO` / `COMMIT_MESSAGE` | GitHub publishing |

For Keycloak SSO, also configure `[auth.keycloak]` in Streamlit secrets.

Sample configuration:
```
[auth]
redirect_uri = "https://your-rcb-opentraining-url/"
cookie_secret = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"

[auth.keycloak]
client_id = "RCB"
client_secret = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
server_metadata_url = "https://replace-with-your-valid-url"
scope = "openid profile email"
```

## Tech stack

Streamlit LangChain MaaS Gemini Docling ChromaDB RAG PiperTTS GeminiTTS D2 ffmpeg MoviePy Antora GitHub
