# Mehul Garg

Student at UW–Madison (graduating May 2028) majoring in Data Science, Economics (Mathematical Emphasis), and Statistics, with certificates in Mathematics and Computer Sciences. I build quantitative finance and machine learning projects, and I care about leakage-safe evaluation, strong baselines, and reporting negative results as plainly as positive ones.

Recruiting for Summer 2027 internships in quantitative research, systematic investing, and data science.

[Portfolio](https://mehulgarguw.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/mehul-garg532/)

## Featured projects

- [macrorates](https://github.com/mehul532/macrorates): U.S. Treasury yield-curve research with Nelson–Siegel and Svensson fitting, Kalman state-space models, and macro-surprise local projections. A random walk still beats the state-space forecasts at 1, 5, and 21 days, and five strategies refitted every month from 2009 to 2026 have Sharpe ratios of 0.09 to 0.26 after costs, with a standard error of 0.24.
- [time-series-momentum-backtester](https://github.com/mehul532/time-series-momentum-backtester): leakage-safe trend-following backtester with transaction costs and parameter sweeps. On SPY from 2000 to 2026, the 12-month rule cuts the maximum drawdown to -31% from -55% for buy-and-hold. Its Sharpe ratio is 0.63 versus 0.51, a gap within its standard error.
- [wasserstein-market-regime-clustering](https://github.com/mehul532/wasserstein-market-regime-clustering): from-scratch 1D Wasserstein k-means that clusters whole return distributions into market regimes, compared with moment k-means, a Gaussian mixture, and volatility alone. On the S&P 500 from 1999 to 2018 the regimes explain 37% of next month's volatility, and volatility alone explains 40%.
- [reverse-dcf-valuation-model](https://github.com/mehul532/reverse-dcf-valuation-model): reverse-DCF solver for the growth, margin, discount rate, and terminal growth implied by a company's enterprise value, with sensitivity tables and a Streamlit dashboard.
- [recommender-system-dl](https://github.com/mehul532/recommender-system-dl): bias, PyTorch deep, and hybrid recommenders on MovieLens 1M under a per-user chronological split. In the first run the bias baseline has the lowest test RMSE (0.931, versus 0.932 for the hybrid and 0.937 for the deep model), with both networks stopped at a 10-epoch cap.

In progress: [mosaic](https://github.com/mehul532/mosaic), an equity-research workflow that lets a claim into its memo only if it restates the SEC text or XBRL fact it cites. On 68 labelled test claims it passes none of the 44 false ones and rejects 5 of the 24 true ones. No language model writes the memo yet.

## Toolbox

Python, SQL, R, Java · pandas, NumPy, SciPy, statsmodels, scikit-learn, PyTorch, LightGBM, XGBoost · Streamlit, pytest, Git, Docker
