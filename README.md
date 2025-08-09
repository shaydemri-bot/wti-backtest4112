
# WTI Strategy Lab v3 — Rules + Insights

## Quick start
```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

**What's new**
- Tab **💡 Insights** שמחשבת פרמטרים מומלצים על סט הנתונים הנוכחי, עם ציון משוקלל:  
  `score = total_usd - λ * |max_drawdown|` + מסנן מינ' עסקאות.
- Tab **❓ מה עושה כל פרמטר** עם טבלת הסברים קצרה.

**Reminder**
- הנתונים מ־yfinance; תוצאות Backtest תלויות טווח/אינטרוול ופרמטרים.
