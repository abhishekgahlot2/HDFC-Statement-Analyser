# HDFC-Statement-Analyser

### Link to the tool: [visualize-hdfc-bank-statement](https://visualize-hdfc-bank-statement.streamlit.app)

This tool reads XLS file of bank statement and analysis it by plotting various graphs. It can help you to understand
your income and expenses patterns, compare different accounts or periods, and identify any anomalies or errors. The tool
is easy to use and compatible with most spreadsheet software.

## Demo

![HDFC Statement Analyser demo](demo/demo.gif)

> The demo above uses the built-in sample statement (no upload needed). A higher-quality
> screen capture is available at [`demo/demo.mp4`](demo/demo.mp4).

### Features shown

| Feature | Screenshot |
| --- | --- |
| Balance trend over time | ![Balance trend](demo/screenshot-balance-trend.png) |
| Daily withdrawals (bar chart) | ![Withdrawals](demo/screenshot-withdrawals.png) |
| Total spent per UPI payee | ![UPI totals](demo/screenshot-upi-totals.png) |

The app also provides statement summary stats (period, totals, averages), a parsed
transaction table, deposit/withdrawal trends, date / month / range filters, and the
highest single transaction and highest-spend day.

## Run locally

```bash
pip install -r requirements.txt
streamlit run Home.py
```

Then open the local URL Streamlit prints (default http://localhost:8501) and tick
**Use Sample Statement** to try it instantly.
