# RCB Setup & Installation Guide

This guide walks through setting up a host to run **Rapid Course Builder (RCB)**

See [README.md](README.md) for an overview and

## Prepare the user account

1. Create the user that will run RCB.
2. Copy your SSH key files to the host (into `~/.ssh/`).
3. Enable passwordless SSH authentication:
   ```
   cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
   ```
4. Grant the user sudo access

## Configure Git

RCB clones and pushes content repositories over Git/SSH, so Git must be configured and able to commit.

Sample configuration:

```
git config --global user.name "Ashish shah"
git config --global user.email "ashish.k.shah@gmail.com"
```

> Replace the name and email with your own.

**Verify access:** clone any content repository and confirm you can commit and push to it before continuing.


## Clone RCB and create the Python environment

```
git clone https://github.com/ashish-k-s/RCB.git
cd RCB

python -m venv venv
source venv/bin/activate

pip install -r requirements.txt
```

## Install Ollama and models (Optional)

Ollama provides local models/embeddings.

```
sudo curl -fsSL https://ollama.com/install.sh | sh
ollama pull granite3.3:8b
ollama pull mxbai-embed-large
```

## Fix SQLite version for ChromaDB

ChromaDB requires SQLite 3.35.0 or newer. Check the current version:

```
sqlite3 --version
python3 -c "import sqlite3; print(sqlite3.sqlite_version)"
```

If it is below 3.35.0, build and install a newer version:

```
sudo dnf groupinstall "Development Tools" -y
sudo dnf install wget tar gcc make readline-devel -y

cd /usr/local/src
sudo wget https://www.sqlite.org/2023/sqlite-autoconf-3430000.tar.gz
sudo tar -xzf sqlite-autoconf-3430000.tar.gz
cd sqlite-autoconf-3430000
sudo ./configure --prefix=/usr/local
sudo make -j$(nproc)
sudo make install

export PATH="/usr/local/bin:$PATH"
export LD_LIBRARY_PATH="/usr/local/lib:$LD_LIBRARY_PATH"
```

Re-check the version before running the app:

```
python3 -c "import sqlite3; print(sqlite3.sqlite_version)"
```

**Tip:** add the two `export` lines to your shell profile (e.g. `~/.bashrc`) so they persist across sessions.


## Install system tools

RCB relies on several external command-line tools.

### D2 (diagram-as-a-code) rendering Image feature

```
curl -fsSL https://d2lang.com/install.sh | sh
```

Example use:

```
d2 my_diagram.d2 output.svg
d2 my_diagram.d2 output.png
```

### FFmpeg (audio/video processing)

```
sudo dnf install ffmpeg-free
```

### Piper TTS voice models (Audio/Video features)

Download the voice model files into the RCB directory. Either clone the full voices repo and copy the files you need:

```
GIT_LFS_SKIP_SMUDGE=1 git clone https://huggingface.co/rhasspy/piper-voices
cp ~/piper-voices/en/en_US/danny/low/en_US-danny-low.onnx* ~/RCB/
```

or download the specific voice files directly into ~/RCB/:

```
wget https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/danny/low/en_US-danny-low.onnx
wget https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/danny/low/en_US-danny-low.onnx.json
```

### LibreOffice & Poppler

```
sudo dnf install libreoffice -y
sudo dnf install poppler-utils
```

---

## Create the `.env` file

Create a `.env` file in the `RCB` directory. Replace all `xxxxx` placeholders with your real credentials.
Keep this file out of version control (it is already in `.gitignore`).

```
# --- GitHub (course publishing) ---
GITHUB_TOKEN = "xxxxx"                 # Replace with your token
GITHUB_USER = "github-user-id"
TEMPLATE_REPO = "RedHatQuickCourses/course-starter-template" # Replace with your repo template path
IS_PRIVATE = False
INCLUDE_ALL_BRANCHES = True
COMMIT_MESSAGE = "AI generated initial content by Rapid Codebase Builder (RCB)"

# --- MaaS: LLM endpoint ---
MAAS_API_KEY = "xxxxx"
MAAS_API_BASE = "https://replace-with-valid-url"


# --- Embeddings (optional MaaS-hosted embedding endpoints) ---
RCB_nomic_embed_API_URL = "https://replace-with-valid-url"
RCB_nomic_embed_API_KEY = "xxxxx"
```

**IMPORTANT:** Treat the `.env` file as a secret.


## Launch RCB

With the virtual environment active, all the required dependencies installed  and the `.env` file in place:

```
source venv/bin/activate
streamlit run "RCB Home.py"
```

Open the app in your browser, log in, and start building courses.
