# FinTech AI Portfolio System

## Project Overview

This project is focused on building an AI-powered portfolio management system step by step.

Current focus:

- Setting up the development environment
- Learning how financial market data is collected
- Fetching stock market data using Python

---

## Completed So Far

### 1. Project Setup

Created project structure:

```text
Fintech Project/
└── data_layer/
```

### 2. Virtual Environment

Created a Python virtual environment:

```bash
python -m venv .venv
```

Activate on Windows PowerShell:

```bash
.\.venv\Scripts\Activate.ps1
```

### 3. Understanding Financial APIs

Learned about:

- APIs
- Stock market data providers
- Alpha Vantage API
- Yahoo Finance (yfinance)

### 4. Data Collection

Using `yfinance` to fetch stock market data.

Install dependencies:

```bash
pip install yfinance pandas
```

Example:

```python
import yfinance as yf

data = yf.download("AAPL", period="5d")
print(data)
```

---

## Learning Progress

- [x] Project initialization
- [x] Virtual environment setup
- [x] Introduction to financial APIs
- [x] Introduction to yfinance
- [ ] Fetch and analyze stock data
- [ ] Data cleaning
- [ ] Technical indicators
- [ ] Machine learning models

---

## Next Step

Fetch Apple (AAPL) stock data successfully and understand the returned DataFrame structure.
