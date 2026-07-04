# Financial Risk Analysis — Python

## 📋 Business Question
Financial institutions need to flag risky transaction patterns early, before they turn into losses. This project builds a Python-based tool that processes customer transaction data and surfaces anomalies worth a closer look.

## 🛠️ Tools Used
- **Python** — pandas, NumPy
- **Anomaly Detection** — statistical/rule-based flagging
- **Data Segmentation**

## 🔍 Approach
1. Cleaned raw customer transaction data (handling missing values, inconsistent formats, outliers)
2. Segmented customers/transactions into meaningful groups for comparison
3. Applied anomaly detection techniques to flag transactions that deviated from expected patterns
4. Summarized findings into a clear output highlighting the highest-risk cases

## 📊 Key Insight
Across 800 transactions spanning 189 accounts, roughly 42% of accounts (79 of 189) sat dormant for 60+ days between transactions, and about 23% of accounts (44 of 189) showed either frequent large withdrawals or high balance volatility — the two clearest early-warning signals of financial stress. A t-test comparing high- vs. low-transaction-volume accounts found no statistically significant difference in average balance (p = 0.41), suggesting transaction frequency alone is a weak risk predictor and should be paired with volatility/withdrawal signals instead.

**Key Insights (bullet points):**
- **Dormancy is widespread:** 79 of 189 accounts (~42%) had a 60+ day gap between consecutive transactions, flagging them as at risk of going inactive or unmonitored.
- **Withdrawal & volatility risk cluster together:** 44 accounts (~23%) had frequent large withdrawals (above the 75th percentile), and a separate 44 accounts showed high balance volatility (top quartile of balance std. deviation) — both used as proxies for potential cash stress or unstable financial behavior.
- **True statistical anomalies are rare but material:** Only 4 transactions (0.5% of all transactions) qualified as outliers under the IQR method, ranging from ~$138K to ~$155K, concentrated in the West region (3 of 4) and mostly Payment/Transfer types — a small enough set to review manually rather than needing automated blocking.
- **No strong link between activity level and balance:** Nearly all accounts fell into the "Low" activity tier (fewer than 5 avg. monthly transactions), and a t-test found no significant balance difference between high- and low-volume accounts (t = 0.83, p = 0.41), so transaction count alone isn't a reliable risk or value indicator.
- **Risk score is fairly uniform across segments:** Average RiskScore (~0.47 overall) varies only slightly by account type (Current lowest at 0.45, Credit highest at 0.49) and by region (Central lowest at 0.46, East highest at 0.49) — risk isn't concentrated in one product or geography, so monitoring rules should apply portfolio-wide rather than targeting a single segment.
- **High-risk-score accounts skew East and South:** Among the top 10% of accounts by RiskScore, the East (19) and South (18) regions had the most flagged accounts, with Credit and Savings account types most represented — a useful starting point for prioritizing manual review.

## 📁 Files in this Repo
- `notebook.ipynb` — full analysis walkthrough
- `data/` — source data (or a note on data source)
- `README.md` — this file

## 🚀 How to Run
```bash
pip install pandas numpy
jupyter notebook notebook.ipynb
```

---
*Part of a 4-project data analytics portfolio. [See all projects →](https://github.com/chalsigit2004)*
