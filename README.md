# Public Health News Generator

A Streamlit prototype that turns a public-health topic into a structured, Traditional Chinese article draft.

The app translates the topic into English, asks an OpenAI model to draft sections on introduction, epidemiology, causes, prevention, and care or treatment, then translates the assembled article and title back into Traditional Chinese. The original English draft remains available in the interface.

## Features

- Topic input through a simple Streamlit interface
- Section-by-section article drafting
- Automatic title generation
- Traditional Chinese output with the English draft retained for review
- A separate experimental script, `pubmed-scholar-integration.py`, exploring PubMed and Google Scholar reference retrieval

## Run locally

```bash
pip install -r requirements.txt
streamlit run ph_article_generator.py
```

Create `.streamlit/secrets.toml` locally and add your own key:

```toml
OPENAI_API_KEY = "your-api-key"
```

Never commit API keys or other secrets to the repository.

## Project status

This is an early learning project and is not actively maintained. Its pinned dependencies and OpenAI API usage reflect the versions available when it was built, so updating the OpenAI client, translation library, and model configuration would be the first step before redeploying it.

Generated health content should be reviewed against current, authoritative sources before publication. This tool is for drafting and learning, not a substitute for medical or public-health expertise.

## 中文說明

這是一個公共衛生文章產生器的早期原型：輸入主題後，程式會分段產生英文草稿，再翻譯成繁體中文，並保留英文原文供檢查。目前未積極維護，重新部署前需要先更新相依套件與 OpenAI API 用法；生成內容發布前也應查核最新且權威的來源。
