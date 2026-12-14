# TA-125 Stock Analysis

Exploratory data analysis of the 125 largest companies on the Tel Aviv Stock Exchange (TA-125 index). We wanted to know how returns relate to dividends, profitability and sector, and whether external data can help explain a sector's performance.

**Team:** Chen Magnezi, Ziv Nagad, Doron Shalmiav · Data Analysis course, Ariel University (2024)

**Tools:** Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter

---

## Data

| Dataset | Source | Size |
|---|---|---|
| TA-125 company indicators: market value, dividends, net profit, equity ratio, sector, returns over 1M / 3M / 6M / 1Y / 3Y | First International Bank of Israel | 125 companies, 36 columns |
| Approved building permits by locality, 2015 – Q1 2024 | Israel Central Bureau of Statistics (CBS) | 1,057 localities |

## What we did

- **Cleaning:** translated Hebrew column and sector names, and converted formatted text (`"1,867"`, `"14.69%"`) to numbers.
- **Outlier analysis:** used the IQR method to find stocks with unusually high or low annual returns, and kept them in the data on purpose to study them.
- **Sector analysis:** compared returns by sector across time horizons.
- **External data:** cross-checked the real-estate sector against CBS building-permit data.

## Key findings

- **Negative-return stocks paid lower dividends:** 40 of the 124 companies with an annual return had a negative one. Their average dividend yield was **2.16%**, compared with **3.68%** for companies with positive returns. Their average return on equity, however, was *higher* (18.0% vs. 13.0%), so a profitable company can still be a losing stock.
- **Tech is the high-risk, high-reward sector:** of the 10 stocks with extreme positive returns, 5 are technology companies, and both extreme losers are technology companies too.
- **Real estate turned down:** the sector averaged **+16.7%** over one year but **−9.5%** over the last three months. Approved building permits fell by about **6%** between 2022 and 2023 (77,846 → 73,222).

These findings describe a single historical snapshot of the data. They show associations, not causes, and are not investment advice.

## Repository structure

```
├── tlv125_analysis.ipynb      # Full analysis (in Hebrew)
├── data/
│   ├── ta125_stocks.csv
│   └── building_permits.csv
├── image/                     # Illustrations used in the notebook
└── requirements.txt
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook tlv125_analysis.ipynb
```
