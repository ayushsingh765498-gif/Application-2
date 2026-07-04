# 📈 Stock & Portfolio Analysis Studio

A free, no-API-key Streamlit app that pulls data straight from **Yahoo Finance** and gives you:

- Full-history OHLC candlestick charts for any NSE/BSE or global ticker
- **Pivot Points** (Daily / Weekly / Monthly) with Support (S1–S3) & Resistance (R1–R3)
- **RSI (14)** and **MACD (12,26,9)**
- **Overbought / Oversold** detection using a mean-reversion (rolling z-score) model
- **Fundamental analysis** (P/E, P/B, ROE, Debt/Equity, margins, growth, etc.)
- **AI Smartness Recommendation** — a transparent, rule-based Buy / Hold / Sell engine
  that combines momentum, trend, mean-reversion and fundamentals. **No LLM / API key
  needed** — it's a deterministic scoring model, and it shows you exactly why it made
  each call.
- A **Portfolio tab** — upload a CSV/XLSX of your holdings and get:
  - Live valuation & P&L
  - Allocation pie chart
  - **Value-at-Risk (downside)** and **Value-at-Gain (upside)**, both historical
    and parametric, at 90/95/99% confidence
  - AI-generated rebalancing suggestions (trim overbought/overweight names,
    consider adding to strong-signal underweight names, flag concentration risk)

> ⚠️ **Disclaimer**: This is an educational tool. Nothing here is investment advice.
> The "AI Smartness" feature is a rule-based quant heuristic, not a licensed advisor,
> and is not connected to any paid API.

---

## 1. Run locally

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install -r requirements.txt
streamlit run app.py
```

Then open the local URL Streamlit prints (usually `http://localhost:8501`).

### Ticker format
- Indian NSE stocks: add `.NS` → `RELIANCE.NS`, `TCS.NS`, `HDFCBANK.NS`
- Indian BSE stocks: add `.BO` → `RELIANCE.BO`
- US stocks: no suffix → `AAPL`, `MSFT`, `TSLA`
- Indices: `^NSEI` (Nifty 50), `^BSESN` (Sensex), `^GSPC` (S&P 500)

### Portfolio file format
CSV or Excel with these columns:

| Ticker      | Quantity | BuyPrice |
|-------------|----------|----------|
| RELIANCE.NS | 10       | 2450     |
| TCS.NS      | 5        | 3600     |

`BuyPrice` is optional (used only to compute P&L). A sample file is included:
`sample_portfolio.csv`.

---

## 2. Deploy for free — GitHub + Streamlit Community Cloud

### Step A — Push the code to GitHub
```bash
cd <your-repo>
git init                       # skip if already a git repo
git add app.py requirements.txt README.md sample_portfolio.csv
git commit -m "Stock & Portfolio Analysis Studio"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```
(Create the empty repo on github.com first if you haven't already — no need to
add a license/readme when creating it, since we're pushing our own.)

### Step B — Deploy on Streamlit Community Cloud
1. Go to **https://share.streamlit.io** and sign in with your GitHub account.
2. Click **"New app"**.
3. Choose:
   - **Repository**: `<your-username>/<your-repo>`
   - **Branch**: `main`
   - **Main file path**: `app.py`
4. Click **"Deploy"**. Streamlit Cloud will read `requirements.txt` automatically
   and install everything — no secrets or API keys are needed for this app.
5. Wait 1–3 minutes. Your app will be live at:
   `https://<your-app-name>.streamlit.app`

### Step C — Redeploy after changes
Every time you `git push` to the `main` branch, Streamlit Community Cloud
automatically redeploys the app. No manual redeploy step needed.

---

## 3. File structure

```
├── app.py                 # Main Streamlit application
├── requirements.txt       # Python dependencies
├── sample_portfolio.csv   # Example portfolio file for testing
└── README.md              # This file
```

## 4. Notes & limitations

- Data comes from Yahoo Finance via the `yfinance` library — it's free but
  unofficial, so occasional rate-limiting or missing fundamentals for some
  tickers is possible. The app degrades gracefully (shows "N/A" / warnings)
  rather than crashing.
- VaR/VaG figures are 1-day-horizon estimates based on trailing 2-year daily
  returns. They are statistical estimates, not guarantees.
- The AI Smartness engine's weights/thresholds are intentionally simple and
  fully visible in `ai_recommendation()` inside `app.py` — tune them to match
  your own view of markets.
