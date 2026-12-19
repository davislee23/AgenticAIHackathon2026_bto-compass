# 🏡 BTO Compass

BTO Compass helps Singapore homebuyers compare Build-To-Order (BTO) flats. Enter your budget, household income, preferred towns and maximum wait to see up to three matching flat options and understand the trade-offs.

Built for the **SimplifyNext Agentic AI Hackathon 2026**.

## How it works

1. **Filter** the February 2026 HDB listings by budget, estimated grants, waiting time and applicant type.
2. **Rank** each option by affordability (30%), location and MRT access (25%), demand (20%), waiting time (15%) and nearby amenities (10%).
3. **Explore** nearby hawker centres and kindergartens on a OneMap-powered map. Ask follow-up questions about grants or eligibility using the built-in HDB policy search.

LangGraph coordinates the workflow. Python calculates the rankings, and an LLM explains the results using retrieved policy documents and saved application rates.

## Quick start

You'll need Git, Python 3.14, a [Groq API key](https://console.groq.com/keys) and a [OneMap token](https://www.onemap.gov.sg/apidocs/).

### 1. Get the project

```bash
git clone https://github.com/davislee23/AgenticAIHackathon2026_bto-compass.git
cd AgenticAIHackathon2026_bto-compass/bto-compass
```

Already cloned the repo? Open a terminal in the inner `bto-compass` folder containing `app.py`.

### 2. Create a virtual environment

**Windows PowerShell**

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS or Linux**

```bash
python3.14 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure API access

Create `.env` beside `app.py` using the template below, or copy `.env.example` if available. Replace the placeholders with your own credentials. Use the same OneMap token for both entries. Never commit `.env`.

```dotenv
LLM_PROVIDER=groq
GROQ_API_KEY=your_groq_key
GROQ_MODEL=llama-3.3-70b-versatile
ONEMAP_API_TOKEN=your_onemap_token
ONEMAP_TOKEN=your_onemap_token
```

### 5. Launch BTO Compass

```bash
python -m streamlit run app.py
```

Open [localhost:8501](http://localhost:8501) or the local URL printed in your terminal. Enter a sample profile and ask **“Which flats fit my budget and have the shortest wait?”**

## Demo notes

- **Data.** The demo uses saved application rates. Ranking expects `data/application_rates_feb2026.json` and defaults to 1.0 when a rate is missing. Verify grant and eligibility estimates with HDB.
- **Privacy.** Payslip extraction sends PDF text to the configured AI provider. Use a sample PDF or enter income manually.

See the [technical guide](bto-compass/README.md) for AWS Bedrock and data ingestion.
