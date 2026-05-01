# NCSU Research Assistant

An AI-powered research assistant that searches NC State University's website, extracts content, grades relevance, and generates answers using LLMs (OpenAI or Anthropic Claude).

## Project Structure

```
chatbot0216-main/
├── user_interface.py               # Streamlit web app (main entry point)
├── ncsu_advanced_config_base.py    # Core research engine & LLM providers
├── secrets.toml.example            # API key configuration template
├── NC-State-University-Logo.png
│
├── src/
│   ├── scraper/
│   │   ├── models.py               # Data models (ScrapedPage, SearchResult, etc.)
│   │   ├── ncsu_scraper.py         # Web scraper (search + content extraction)
│   │   ├── content_aggregator.py   # Content processing & aggregation
│   │   ├── markitdown_extractor.py # MarkItDown-based full content extraction
│   │   ├── ncsu_search_extractor.py
│   │   └── sitemap_crawler.py
│   └── utils/
│       └── logger.py
│
└── results/                        # Research output (auto-saved here)
    ├── answer_*.txt
    ├── data_*.json
    └── config_*.yaml
```

## Quick Start

### Local

```bash
git clone <your-repo-url>
cd chatbot0216-main

pip install -r requirements.txt

# Create .env with your API key
echo "OPENAI_API_KEY=sk-your-key-here" > .env

streamlit run user_interface.py
```

Open `http://localhost:8501` in your browser.

### Streamlit Cloud

1. Fork this repo
2. Go to [share.streamlit.io](https://share.streamlit.io) → New app → connect repo
3. Set main file to `user_interface.py`
4. Add your API key under App Settings → Secrets:
   ```toml
   [openai]
   api_key = "sk-your-key-here"
   ```

## Configuration

In the app sidebar you can set:
- **API key** and provider (OpenAI / Anthropic / Mock)
- **Model** (e.g. `gpt-4o-mini`, `claude-3-sonnet`)
- **Top-K results**, max pages to extract, and relevance threshold

Or edit `ncsu_advanced_config_base.py` directly for command-line use.

## Requirements

- Python 3.10+
- Chrome (for Selenium-based scraping)
- OpenAI or Anthropic API key
