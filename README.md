# Core-Satellite Portfolio Analysis

A Jupyter notebook that analyses a personal Core-Satellite portfolio the way a retail investor would. It calculates risk and return, tests whether the numbers are reliable, checks for concentration and correlated holdings, and tests what a new position would add.

This is a learning and research project. It is not financial advice.

## What is in this repository

- `Jupyter_codebase_clean.ipynb`: the notebook. It has seven cells that run in order.
- `data/transactions.csv`: a sample trade ledger. The tickers, names, quantities and prices are fake.
- `data/kill_switch.csv`: a sample kill-switch file. The criteria and values are fake.
- `LICENSE`: the MIT licence.

The notebook reads the two CSV files from the `data` folder. Both files are samples, so the results from them describe no real portfolio. Replace them with your own files to use the notebook for real.

## What each cell does

1. **Config and ledger.** Reads the trade ledger and works out what you hold and what it cost.
2. **Kill switch.** Checks each holding against its own fundamental threshold and gives it a status: GREEN, ORANGE, RED, or GREY (not reviewed yet).
3. **Data.** Downloads prices from Yahoo Finance, converts them to euros, and prints an audit table.
4. **Metrics and optimizer.** Calculates return, volatility and Sharpe ratio for each asset. Finds the Max Sharpe and Minimum Variance portfolios within the model's limits, and draws the efficient frontier.
5. **Charts and bootstrap.** Tests how reliable the Sharpe ratios are by resampling the history, and draws the summary charts.
6. **Weakness check.** Looks at concentration, correlation clusters, and the effect of adding a 5% position in each candidate.
7. **Historical range.** Shows the range of outcomes for 1 euro over 1, 5 and 10 years, if the next years look like the past two.

## How to run it

1. Install Python 3.10 or newer, and Jupyter.
2. Install the libraries:

   ```
   pip install numpy pandas yfinance scipy matplotlib
   ```

3. Keep the `data` folder next to the notebook, with `transactions.csv` and `kill_switch.csv` inside it.
4. Open the notebook and choose **Run All**, or run the cells from the top.
5. Cell 1 sets the folder path. Cell 3 holds your current holdings and cash. Replace the sample values there with your own.

Restart the kernel and run from the top after any change to Cell 1 or Cell 3.

## Important limits

- **Short history.** The analysis uses about two years of daily prices. That is not enough to judge a long-term strategy.
- **In-sample results.** The optimizer is fitted to the same data it is scored on. Its results describe that period, not the future.
- **Simple resampling.** The bootstrap picks single days at random. Real markets have streaks, so the true uncertainty is probably larger than shown.
- **Assumed rates.** The risk-free rate is 3%, and cash earns it. Change this in Cell 1 if it doesn't match your situation.
- **Yahoo Finance.** Prices come from Yahoo. Tickers can change or stop working. Some currencies are marked VERIFY in the code and should be checked.
- **Labels are a choice.** The asset-class labels and the candidate tags are opinions. Review them before relying on them.
- **No price or valuation view.** The notebook does not say whether a stock is cheap or expensive.

## Licence

This project is released under the MIT Licence. See the `LICENSE` file.
