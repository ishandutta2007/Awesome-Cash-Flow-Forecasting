# Awesome-Cash-Flow-Forecasting

# Top Cash Flow Forecasting & Treasury Liquidity Ecosystem

<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![Awesome](https://awesome.re)](https://github.com)
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

</div>

---

# 🚀 Awesome Cash Flow Forecasting

> 🌟 A curated directory of leading enterprise Treasury & Liquidity Forecasting suites (`Kyriba`, `Trovata`, `Cashforce / TIS`, `Agicap`, `Tesorio`), SMB 13-week cash-flow tools (`Float`, `Pulse`, `Dryrun`, `Fathom`, `Xero Cash Flow Insights`), open-source cash-flow & double-entry ledgers (`Firefly III`, `Actual Budget`, `ERPNext`, `Odoo`), and quantitative time-series/econometric forecasting libraries (`Prophet`, `StatsForecast`, `Darts`, `Chronos`) for **Direct & Indirect Cash Forecasting**, **Multi-Bank Liquidity Visibility**, and **Working Capital Optimization**.

---

## 📌 Overview

As CFOs, corporate treasurers, and startup founders manage multi-bank liquidity, unpredictable customer AR collection timing, FX exposure, and 13-week rolling cash runways, **Cash Flow Forecasting Software** unifies real-time bank APIs, ERP open receivables/payables, and ML/statistical projections into dynamic "what-if" liquidity scenarios.

This repository tracks the end-to-end cash flow forecasting and liquidity planning stack:
- ☁️ **SaaS / Hosted Platforms**: Enterprise Treasury & Cash Forecasting leaders (**Kyriba**, **Trovata**, **Cashforce / TIS**, **Agicap**, **Tesorio**) and SMB / mid-market operational cash-flow forecasting platforms (**Xero Cash Flow Insights**, **Fathom**, **Float**, **Pulse**, **Dryrun**).
- 🛠️ **Open-Source GitHub Projects**: Self-hosted cash-flow projection & double-entry financial engines (**Firefly III**, **Actual Budget**, **ERPNext**, **Odoo**, **Akaunting**, **Dolibarr**, **Maybe Finance**, **GnuCash**), plain-text CLI cash-flow forecasters (**hledger**, **Beancount / Fava**, **Ledger**, **Wallos**), quantitative time-series & ML forecasting engines (**Prophet**, **StatsForecast**, **Darts**, **NeuralForecast**, **Chronos**, **sktime**), and bank statement / ISO 20022 parsers (**Moov ISO 20022**, **ofxparse**, **mt940**).
- 📑 **Treasury & Cash Forecasting Standards**: Global bank-feed and liquidity modeling specifications (`ISO 20022 camt.052 / camt.053`, `SWIFT MT940 / MT942`, `PSD2 / Open Banking APIs`, `Direct 13-Week Cash Flow`, `Indirect Three-Way Cash Flow`) enabling real-time intraday cash positioning and deterministic forecast variance tracking.

---

## 📑 Table of Contents

- [💡 What is Cash Flow Forecasting Software?](#-what-is-cash-flow-forecasting-software)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 What is Cash Flow Forecasting Software?

| Forecasting Approach | Data Inputs & Horizon | Primary Focus |
|:---|:---|:---|
| **Direct Short-Term (13-Week) Forecasting** | Open AR Invoices, AP Bills, Payroll & Bank Feeds | 🌊 Projecting daily and weekly cash balances over a 90-day / 13-week horizon using real-time bank APIs and customer payment behavior (`Float`, `Trovata`, `Agicap`, `Tesorio`). |
| **Indirect & Three-Way Cash Forecasting** | Projected `P&L` + `Balance Sheet` Working Capital | 📊 Deriving medium- to long-term cash flow from revenue growth, gross margin, DSO/DPO assumptions, CapEx, and debt schedules (`Fathom`, `Kyriba`, `Dryrun`). |
| **Open-Source Cash Engines & Time-Series ML** | Self-Hosted Ledgers + Statistical/AI Time Series | 🛠️ Automating recurring cash-flow schedules (`Firefly III`, `Actual Budget`, `hledger`) and running probabilistic ARIMA/Prophet/Foundation forecasts (`StatsForecast`, `Chronos`). |

---

## 📊 Sector Overview & Market Dynamics

> The global Treasury Management and Cash Flow Forecasting software market exceeds **$6.5 billion** annually and is accelerating as real-time **Open Banking APIs**, **ISO 20022 bank feeds**, and **AI-driven AR collection prediction** replace manual Excel spreadsheet consolidation. Enterprise treasuries rely on **Kyriba**, **Trovata**, **Cashforce (TIS)**, **Agicap**, and **Tesorio** for multi-bank, multi-currency liquidity forecasting, while SMBs adopt **Xero Cash Flow Insights**, **Fathom**, **Float**, **Pulse**, and **Dryrun**—and engineering-led finance teams build sovereign forecasting pipelines on **Firefly III**, **Actual Budget**, **ERPNext**, **Prophet**, and **StatsForecast**.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial SaaS platforms for Cash Flow Forecasting, Liquidity Management, and Working Capital Prediction. Companies are **sorted by size (market cap/valuation/revenue, descending)**:

| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Forecasting & Bank/ERP Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Xero (Cash Flow Insights / Analytics Plus)](https://xero.com)** | **~$15B+ Market Cap** (ASX: XRO; NZ$1.7B+ annual revenue) | 🔵 Built-in **Short-Term Cash Flow** projection and **Analytics Plus** module forecasting 30- to 90-day bank balances directly from unpaid invoices, bills, and recurring transactions. | 30/60/90-day cash-flow projections, scenario modeling & native Xero bank feeds | **$27–$32/month** (Early/Starter includes 30-day cash flow); **$54–$59/month** (Standard, 90-day) | **30-day free trial** with full access to Cash Flow Insights & demo company |
| **[Fathom (The Access Group)](https://fathomhq.com)** | **~$11B+ Parent Valuation** (Acquired by The Access Group; 85,000+ businesses) | 📈 Visual financial analysis and interactive **three-way cash-flow forecasting** featuring drag-and-drop micro-forecasts, business roadmaps, and multi-entity consolidation. | Three-way cash-flow forecasting, driver scenarios; Xero, QuickBooks Online, MYOB & Excel | **$53/month** (Starter for 1 company); **$275/month** (Silver for up to 10 companies) | **14-day free trial** with full access to three-way cash-flow forecasting & reports |
| **[Kyriba](https://kyriba.com)** | **~$1.2B+ Valuation** (Backed by Bridgepoint & General Atlantic; $400M+ ARR) | 🏛️ Enterprise **Liquidity Performance Platform** unifying multi-bank cash management, AI-driven **Cash Forecasting**, FX risk management, and working capital optimization. | 1,000+ pre-built bank connectors (`SWIFT`, `ISO 20022`, `API`), ERP sync & AI cash forecasting | **Custom enterprise pricing** (Typically **$40,000–$150,000+/year** based on banks, entities & modules) | **No permanent free tier**; tailored enterprise treasury & liquidity demo upon inquiry |
| **[Agicap](https://agicap.com)** | **~$500M+ Valuation** ($165M+ raised, Series C) | 🇪🇺 Leading European and global **Cash Flow Management & Forecasting** SaaS connecting directly to 3,500+ banks and ERPs for real-time liquidity monitoring and scenario planning. | Direct Open Banking / EBICS / SWIFT feeds, multi-entity consolidation, AR/AP & ERP sync | **Custom / Tiered pricing** (Starts **~€200–€400+/month** scaled by entities, bank accounts & revenue) | **Free interactive demo** & custom cash-flow template walkthrough upon request |
| **[Trovata](https://trovata.io)** | **~$250M+ Valuation** ($53M+ raised, Series B; J.P. Morgan/Wells Fargo backed) | ⚡ Open-banking-native **Enterprise Cash Management & Forecasting** platform automating multi-bank data aggregation (`J.P. Morgan`, `BofA`, `Citi`, `Wells Fargo`) and ML cash forecasts. | Direct corporate bank APIs, multi-currency cash positioning, ML forecasting & ERP integrations | **Custom mid-market / enterprise pricing** (Starts **~$1,500–$3,000+/month** by bank accounts & volume) | **No permanent free tier**; guided live bank-API & forecasting demo upon inquiry |
| **[Cashforce (TIS — Treasury Intelligence Solutions)](https://tispayments.com)** | **~$250M+ Parent Valuation** (Acquired by TIS; $130M+ raised) | ⚙️ Enterprise **Cash Forecasting & Working Capital Analytics** engine using ML to predict customer payment behavior (`DSO`) and simulate multi-entity liquidity scenarios. | ERP open-item (`AR`/`AP`) AI payment prediction, multi-bank connectivity & variance tracking | **Custom enterprise pricing** (Enterprise SaaS subscription scoped by entities & ERP connectors) | **No permanent free tier**; tailored enterprise cash-forecasting demo upon request |
