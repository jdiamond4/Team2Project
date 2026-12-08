# DS 3001 Semester Project

## Project information

- **Project title:** Insider Purchase Market Outperformance
- **Team members:** Meena Sakthi, Abdul-Salam Gidado, BAI Yongqi, Justin Diamond
- **Repository URL:** https://github.com/jdiamond4/Team2Project

## Repository structure

```text
.
├── README.md
├── notebook.ipynb
├── final_report.docx
└── data/
    ├── README.md
    └── companies/
        └── sp500_companies.csv
```

- `notebook.ipynb` contains the complete analysis and reproduces the results in
`final_report.docx`.
- `final_report.docx` contains the final written report.
- `data/companies/sp500_companies.csv` contains the S&P 500 company snapshot.
- SEC filings and Yahoo Finance prices are downloaded and cached automatically
when the notebook runs.

## How to run the project

You need Python 3, `curl`, an internet connection, and enough free disk spacefor the downloaded SEC and market-price data. Alternatively you can import the repository and click run all. 

1. Clone the repository and enter the project folder:
   ```bash
    git clone https://github.com/jdiamond4/Team2Project.git
    cd Team2Project
   ```
2. Create a virtual environment and install the required packages:
   ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    python -m pip install jupyter pandas numpy matplotlib seaborn yfinance scikit-learn
   ```
3. Start Jupyter:
   ```bash
    jupyter notebook notebook.ipynb
   ```
4. In Jupyter, select **Kernel > Restart Kernel and Run All Cells**.

The first time you run the notebook it will have to download all 28 quarterly SEC insider-transaction datasets and  
historical prices from Yahoo Finance, so it will take longer than any later runs. Downloaded files are saved under `data/` and are excluded from Git due to their size.
