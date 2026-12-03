# Advanced Data Visualization — Cybersecurity

AD450 Data Science | Week 10

## Overview

Advanced data visualization of network traffic, security screening, and financial market behavior using CICIDS2017 and CrowdStrike historical stock data.

## Datasets

- [CICIDS2017 — Kaggle](https://www.kaggle.com/datasets/datcolabssnet/cicids2017-network-attack-detection-dataset)
- [CICIDS2017 — Original Research](https://www.unb.ca/cic/datasets/ids-2017.html)
- [CrowdStrike Historical Stock Data — Yahoo Finance](https://finance.yahoo.com/quote/CRWD/history/)

## Visualizations

### Bubble Chart — Network Traffic Relationships

Average flow duration, packet count, and scaled transmitted byte volume across 15 traffic classifications.

![Bubble Chart](images/bubble_chart.png)

### Funnel Chart — Network Security Screening

Progressive network traffic filtering based on classification, duration, packet count, and transmitted data volume.

![Funnel Chart](images/funnel_chart.png)

### Candlestick Chart — CrowdStrike Stock Performance

Historical open, high, low, and close (OHLC) stock prices surrounding the July 19, 2024 global IT outage.

![Candlestick Chart](images/candlestick_chart.png)

## Key Findings

- Heartbleed and Infiltration exhibit significantly higher average packet counts and transmitted byte volumes.
- Packet volume screening produces the largest proportional funnel reduction of 99.49%.
- CrowdStrike experienced significant stock price declines following the July 19, 2024 global IT outage.

## Technologies

Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, yfinance, Jupyter Notebook, and uv.

## Setup

Install dependencies:

```bash
uv sync
```

Launch Jupyter Notebook:

```bash
uv run jupyter notebook
```

Open `advanced_visualization.ipynb` and execute all cells.

## Dataset Dependencies

The notebook references the existing Week 9 dataset:

`../../WK9/dynamic-visualization/CICIDS2017.csv`

Historical stock data is retrieved through yfinance and requires an internet connection.

## Notebook

[Advanced Visualization Notebook](advanced_visualization.ipynb)
