# 🎈 Streamlit + LLM Examples App

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/streamlit/llm-examples?quickstart=1)

Starter examples for building LLM apps with Streamlit.

## Overview of the App

This app showcases a growing collection of LLM minimum working examples.

Current examples include:

- Chatbot
- File Q&A
- Chat with Internet search
- LangChain Quickstart
- LangChain PromptTemplate
- Chat with user feedback

## Demo App

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://llm-examples.streamlit.app/)

### Get an OpenAI API key

You can get your own OpenAI API key by following the following instructions:

1. Go to https://platform.openai.com/account/api-keys.
2. Click on the `+ Create new secret key` button.
3. Next, enter an identifier name (optional) and click on the `Create secret key` button.

### Enter the OpenAI API key in Streamlit Community Cloud

To set the OpenAI API key as an environment variable in Streamlit apps, do the following:

1. At the lower right corner, click on `< Manage app` then click on the vertical "..." followed by clicking on `Settings`.
2. This brings the **App settings**, next click on the `Secrets` tab and paste the API key into the text box as follows:

```sh
OPENAI_API_KEY='xxxxxxxxxx'
```

## Run it locally

### macOS / Linux

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run Chatbot.py
```

### Windows (PowerShell)

```powershell
python -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m streamlit run Chatbot.py
```

### Notes & troubleshooting

- **Python 3.13+ / `requirements.txt` conflicts:** Older pins in `requirements.txt` (such as `langchain==0.0.350` requiring `numpy<2`) may not have prebuilt wheels on Python 3.13+. If you only want `Chatbot.py`, install the minimal dependencies instead:
  ```powershell
  python -m pip install streamlit openai
  python -m streamlit run Chatbot.py
  ```
  For the LangChain-based pages in `pages/`, use Python 3.11 or 3.12 if available.
- **Application Control / AppLocker blocks:** If `.exe` shims under `.venv\Scripts\` (like `pip.exe` or `streamlit.exe`) are blocked by policy, invoke modules via `python -m ...` or move the project out of restricted folders such as `Downloads`.
