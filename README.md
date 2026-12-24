# Google Maps Business Data Extractor (Python/Playwright)

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python)](https://www.python.org/)
[![Selenium](https://img.shields.io/badge/Selenium-Automation-43B02A?logo=selenium)](https://www.selenium.dev/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![License](https://img.shields.io/badge/License-Open%20Source-orange)](https://github.com/carnoba)

A Python/Playwright script that collects publicly listed business data from Google Maps search results for research and lead-qualification workflows. No Google Maps API key is required.

## 🚀 Why Use This Scraper?

Paying for expensive B2B lead platforms or Google API keys is over. This scraper bypasses the need for official APIs by utilizing intelligent web automation, allowing you to build high-quality databases for:
- Local SEO Audits
- Cold Email Outreach
- Competitor Analysis
- Market Research

## Features

- **Configurable extraction scope**: Runs until the configured query/pages are exhausted; practical limits depend on machine, network, and target-site behavior.
- **Deep Data Mining**: Extracts Business Name, Phone Number, Address, Website, Ratings, and Review Count.
- **Auto-Navigation**: Automatically handles pagination, scrolling, and infinite load elements.
- **Export Ready**: Saves data directly into clean, structured CSV files for immediate use.
- **Headless Mode Support**: Run the bot in the background without interrupting your workflow.
- **Anti-Detect Measures**: Built-in delays and behavior patterns to reduce blocking risk.

## 🛠 Tech Stack

- **Engine**: Python
- **Automation**: Selenium WebDriver
- **Parsing**: BeautifulSoup4 / Selenium Selectors
- **Data Structuring**: Pandas

## 📁 Repository Structure

```
├── selenium bot/           # Core automation engine and scripts
├── (Outputs)/              # Automatically generated lead CSVs
└── README.md               # User manual and documentation
```

## ⚙️ Installation & Usage

1. **Clone the Repo**:
   ```bash
   git clone https://github.com/carnoba/FREE-google-maps-scraper-bot.git
   ```
2. **Install Dependencies**:
   ```bash
   pip install -r "selenium bot/requirements.txt"
   ```
3. **Configure Settings**:
   Edit the target search queries in the main script.
4. **Execute**:
   ```bash
   python "selenium bot/selenium_scout.py"

   ```

## 🛡️ Disclaimer

This tool is for educational and research purposes only. Ensure you comply with Google’s Terms of Service and local data privacy laws (GDPR, etc.) when scraping public data.

## ⭐ Show your Support!

If this tool saves you money on lead generation, please give it a **Star**! 🌟

---
**Maintained by [Carnoba](https://github.com/carnoba)**

#Tags
#GoogleMaps #WebScraping #LeadGeneration #B2BMarketing #Python #Selenium #Automation #SEO #DataExtraction #FreeTools
