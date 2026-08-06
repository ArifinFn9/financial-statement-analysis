# 📈 PT Indofood CBP Tbk (ICBP) Financial Performance Dashboard — (2023–2025)

> **An Interactive Corporate Financial Statement & Financial Ratio Analysis Dashboard built with Microsoft Excel, DAX, and Power BI.**
> 
> 🌐 **Live Portfolio Showcase:** [View Interactive Project](https://njenz.vercel.app/en/projects/financial_dashboard)

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Microsoft Excel](https://img.shields.io/badge/Microsoft%20Excel-Data%20Prep-217346?logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Financial%20Ratios-0078D4)
![Financial Analysis](https://img.shields.io/badge/Financial%20Analysis-Corporate%20Finance-006600)

[🖼️ Preview](#-dashboard-preview) • [📌 Overview](#-project-overview--business-objective) • [📊 Financial Summary](#-3-year-financial-performance-summary) • [🧠 Key DAX Measures](#-key-dax-measures) • [📁 Structure](#-repository-structure)

---

## 🖼️ Dashboard Preview

![Financial Performance Dashboard](Dashboard.png)

---

## 📌 Project Overview & Business Objective

Evaluating multi-year corporate financial performance requires analyzing revenue trajectories, profit conversion margins, liquidity cushions, and capital structure leverage.

This project performs a comprehensive **3-Year Financial Statement Analysis (FY2023 – FY2025)** for **PT Indofood CBP Sukses Makmur Tbk (ICBP)**, transforming raw audited financial statements into an executive-level Power BI dashboard.

---

## 📊 3-Year Financial Performance Summary

| Metric Ratio | FY 2023 | FY 2024 | FY 2025 | 3-Year Trend | Analysis & Financial Health |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Gross Profit Margin (GPM)** | 37.00% | 37.04% | **35.22%** | 🟡 Slight Dip | Pricing power intact despite raw material cost fluctuations. |
| **Net Profit Margin (NPM)** | 10.29% | 9.75% | **12.32%** | 🟢 Upward | Strong bottom-line conversion efficiency in FY2025. |
| **Return on Equity (ROE)** | 11.26% | 10.56% | **12.52%** | 🟢 Upward | High return generated on shareholder capital. |
| **Current Ratio** | 3.51x | 4.09x | **4.15x** | 🟢 Strong | Robust liquidity buffer covering short-term obligations. |
| **Debt-to-Equity (DER)** | 0.92x | 0.88x | **0.84x** | 🟢 Improving | Controlled debt leverage with conservative capital structure. |

---

## 🧠 Key DAX Measures

### 1. Profitability Ratios
```dax
// Gross Profit Margin (GPM)
GPM = DIVIDE(SUM(Laporan[Laba Kotor]), SUM(Laporan[Pendapatan]), 0)

// Net Profit Margin (NPM)
NPM = DIVIDE(SUM(Laporan[Laba Bersih]), SUM(Laporan[Pendapatan]), 0)

// Return on Equity (ROE)
ROE = DIVIDE(SUM(Laporan[Laba Bersih]), SUM(Laporan[Total Ekuitas]), 0)
```

### 2. Liquidity & Solvency Ratios
```dax
// Current Ratio
Current Ratio = DIVIDE(SUM(Laporan[Aset Lancar]), SUM(Laporan[Liabilitas Lancar]), 0)

// Debt to Equity Ratio (DER)
DER = DIVIDE(SUM(Laporan[Total Liabilitas]), SUM(Laporan[Total Ekuitas]), 0)
```

---

## 📁 Repository Structure

```text
financial-statement-analysis/
├── data/
│   ├── FinancialStatement-2023-Tahunan-ICBP.xlsx
│   ├── FinancialStatement-2024-Tahunan-ICBP.xlsx
│   ├── FinancialStatement-2025-Tahunan-ICBP.xlsx
│   └── Laporan Keuangan Mentah.xlsx
├── powerbi/
│   └── Dashboard.pbix
├── Dashboard.png
└── README.md
```

---

## 👤 Author & Disclaimer

- **Author:** **Muhammad Arifin Fadhil Nugroho** — *Financial Data Analysis & Power BI Portfolio*
- **Disclaimer:** Financial data sourced from official audited annual reports of PT Indofood CBP Sukses Makmur Tbk (ICBP) for portfolio analysis demonstration.
