<h1 align="center">Giuseppe Savoia</h1>

<p align="center">
  <b>Backend engineer who speaks finance.</b><br>
  I build the software behind investment decisions: valuation models, factor research, point-in-time backtests and the data pipelines that feed them.
</p>

<p align="center">
  <a href="mailto:savoiag1@gmail.com"><img src="https://img.shields.io/badge/Email-savoiag1%40gmail.com-D14836?logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Location-Italy-009246" alt="Italy">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open_to-Backend_·_Quant_·_Equity_Research_·_Fintech-2ea44f" alt="Open to Backend, Quant, Equity Research and Fintech roles">
</p>

---

### In 30 seconds

- 💼 **Backend developer** by day: Java and Spring Boot, APIs and data-heavy services.
- 🎓 **Master's in Finance** at Rome Business School (in progress): valuation, corporate finance, private equity, risk.
- 📈 **Built [quant-engine](https://github.com/GiuseppeSavoia/quant-engine)**, a full equity-research platform on the S&P 500, from SEC filings to a React app: 760 tests, all offline.
- 🔬 **Research discipline**: pre-registered tests, out-of-sample checks and multiple-testing corrections. My README files say which ideas *failed*.

### What I bring

| To a finance team | To an engineering team |
|---|---|
| **Valuation**: DCF and reverse DCF, Damodaran-style value drivers, cost of capital (regression betas, synthetic ratings), LBO screen, Merton distance to default | **Backend**: Java / Spring Boot at work; Python, FastAPI and SQLite for my own products |
| **Factor & portfolio research**: 17 classic factors, Fama-French regressions, resampled frontier and min-CVaR optimisation, GARCH-family volatility models | **Data engineering**: SEC EDGAR XBRL data lake (600+ companies, 15M+ values), versioned schema, rate-limited ingestion with retries, nightly scheduled pipeline |
| **Backtesting done honestly**: point-in-time fundamentals by filing date, historical index membership, deflated Sharpe ratio, White's Reality Check | **Testing**: offline suites with fake data sources (`pytest`, `vitest`, `node:test`), deterministic results across runs |
| **Fundamental analysis**: Piotroski, Altman, Beneish, 13F and insider data, sector-specific metrics for banks, insurers and REITs | **Full stack**: React + TypeScript front ends, Streamlit dashboards, native macOS apps |

### Featured work

<a href="https://github.com/GiuseppeSavoia/quant-engine"><img src="https://raw.githubusercontent.com/GiuseppeSavoia/quant-engine/main/docs/screenshots/qe-investor-panel.png" alt="quant-engine: company page with verdict and legendary-investors panel (demo data)"></a>

**🏛️ [quant-engine](https://github.com/GiuseppeSavoia/quant-engine)**: deterministic equity-research engine for the S&P 500 and major European stocks.
- Rule-based verdict per company: quality, financial strength, price and red flags, with every piece of evidence shown.
- "Legendary investors" panel: 20 published strategies (Buffett, Munger, Graham, Lynch...) translated into explicit rules, each with its own point-in-time backtest.
- Excel model export with live formulas, research notes and an investment pipeline.
- Python · pandas · NumPy · scikit-learn · FastAPI · React · SQLite

| Project | What it shows | Stack |
|---|---|---|
| 🧠 **[neural-net-from-scratch](https://github.com/GiuseppeSavoia/neural-net-from-scratch)** | Neural network written from scratch in NumPy, with every forward and backward pass by hand and a numerical gradient check per layer: **99.59% on MNIST**, test set used once. Extended to option pricing, where the Greeks (delta, gamma, vega) are exact derivatives of the network via reverse and forward mode, the idea behind AAD. | Python · NumPy · pytest |
| 🔎 **[sec-filings-search](https://github.com/GiuseppeSavoia/sec-filings-search)** | Full-text search over S&P 500 10-K filings with the exact passage and a link to sec.gov, plus year-over-year Risk Factors diffs. BM25 written from scratch (no LLMs), evaluated on 28 hand-labelled queries against a TF-IDF baseline. | Python · NumPy · SciPy · FastAPI |
| ✨ **[learnai](https://github.com/GiuseppeSavoia/learnai)** | Adaptive coach for chess (Stockfish, Lichess puzzles, Glicko-2 ratings) and CFA® / GMAT™ prep. Product thinking, a rating engine and a native macOS app. | FastAPI · React 19 · TypeScript |
| 🏎️ **[muretto-box](https://github.com/GiuseppeSavoia/muretto-box)** | F1 race-engineer pit wall: live gaps, tyre degradation, pit-stop rejoin prediction. Real-time data modelling with zero dependencies. | Node.js · vanilla JS |
| 📡 **[f1-telemetry-live](https://github.com/GiuseppeSavoia/f1-telemetry-live)** | Records the official live-timing feed and charts every lap of every driver during a Grand Prix. A streaming ingestion service. | Python · FastF1 · FastAPI · Plotly |

### Low RAM macOS apps

Small native utilities for a 16 GB Mac: Swift + AppKit, zero dependencies, one source file each. Every README reports the memory I actually measured.

| App | What it does | RAM |
|---|---|---|
| 📋 **[low-ram-clip](https://github.com/GiuseppeSavoia/low-ram-clip)** | Clipboard history for text and images, ⌘⇧V at the cursor. Images live on disk, not in memory. | ~20 MB |
| 📊 **[low-ram-monitor](https://github.com/GiuseppeSavoia/low-ram-monitor)** | Memory usage in the menu bar, heaviest processes, one-click quit and a swap alert. | ~10 MB |
| ✏️ **[low-ram-note](https://github.com/GiuseppeSavoia/low-ram-note)** | ⌥Space from anywhere, type, Enter: the line is appended to a Markdown inbox. | ~10 MB |
| ☕ **[low-ram-awake](https://github.com/GiuseppeSavoia/low-ram-awake)** | Keeps the Mac awake for a set time with a native power assertion, no helper process. | ~9 MB |
| 𝕏 **[low-ram-x](https://github.com/GiuseppeSavoia/low-ram-x)** | x.com in a single WKWebView: no autoplay, trackers blocked, page unloaded when hidden. | ~200–400 MB |

### Tech

**Languages**&nbsp; ![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-003B57?logo=sqlite&logoColor=white)<br>
**Backend**&nbsp; ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)<br>
**Data & quant**&nbsp; ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![Excel](https://img.shields.io/badge/Excel_modelling-217346?logo=microsoftexcel&logoColor=white)<br>
**Front end**&nbsp; ![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) ![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)<br>
**Tools**&nbsp; ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white) ![macOS](https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white)

### How I work

- **Numbers you can audit**: every parameter lives in config and every result can be traced back to a filing.
- **Falsify before you sell**: an idea has to survive an out-of-sample test before it reaches the UI.
- **Ship it**: from scraper to model to an app someone can double-click.

<p align="center"><sub>🪂 Off the keyboard: sports, skydiving, anime and manga.</sub></p>
