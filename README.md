# Typing Stats Lab

A single-page web app that turns a [Monkeytype](https://monkeytype.com) results export into a full statistical report. Drop in your CSV and get descriptive statistics, progress tracking, regression forecasts, hypothesis tests, outlier detection and 11 interactive graphs. Everything runs in the browser, so your data never leaves your device.

The project also includes the original Python analysis script it was ported from.

## Features

- **Drag-and-drop CSV upload** with no backend, no account and no data sent anywhere
- **Overview cards:** total tests, active days, average and best WPM, accuracy and consistency
- **Descriptive statistics:** mean, median, mode, weighted, geometric and harmonic means, variance, standard deviation, coefficient of variation, IQR, quartiles, deciles, z-scores, percentile rank, skewness and kurtosis
- **Frequency distribution** with relative, cumulative and density columns
- **Progress analysis:** monthly averages and change, first-vs-recent improvement, compound growth rate and trend significance
- **Regression and forecasting:** linear and exponential fits, a 30-day prediction, days to reach a target WPM, moving-average and exponential-smoothing forecasts
- **Accuracy and efficiency:** error rate, net vs gross WPM, accuracy-adjusted WPM, errors per minute, words and characters per error
- **Correlations:** Pearson and Spearman with p-values, plus a correlation heatmap
- **Hypothesis tests:** confidence interval, one-sample t-test against a target, Welch t-test, Mann-Whitney U, paired t-test, ANOVA across test types and weekdays, Jarque-Bera normality test
- **Outlier detection:** IQR, Z-score and modified Z-score methods
- **11 graphs:** histogram, WPM over time with moving and cumulative averages, daily and monthly averages, WPM vs accuracy, hourly and weekday patterns, ogive, Q-Q plot, rolling standard deviation, and regression with forecast
- **Filters:** analyse all tests or a single test type (for example only 60-second tests), and set your own target WPM
- **Light and dark themes** with a toggle, following the system preference by default

## Technologies

| Area | Technology |
| --- | --- |
| Structure and logic | HTML5 and vanilla JavaScript (ES6+), in one self-contained file |
| Styling | CSS3: custom properties, grid, flexbox, `backdrop-filter` glassmorphism, `color-mix()` |
| Charts | [Chart.js](https://www.chartjs.org) 4.4.1 (UMD build via jsDelivr) |
| Typography | [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans) (weights 400, 500, 600, 700) via Google Fonts |
| Statistics engine | Custom JavaScript: incomplete beta and gamma functions for t and F p-values, rank-based tests, linear regression, quantiles and moments |
| Original analysis | Python with pandas, NumPy, SciPy, Matplotlib, seaborn and scikit-learn |
| Theme colours | `#010736`, `#0D1C42`, `#22396F`, `#FCF1D0`, with brighter accents for charts |

## How it works

1. The CSV is read in the browser with the `FileReader` API and parsed with a small quote-aware parser.
2. Monkeytype columns are mapped to analysis fields: `wpm` is net WPM, `rawWpm` is gross WPM, `acc` is accuracy, `testDuration` is duration, and `charStats` (`correct;incorrect;extra;missed`) gives the error counts.
3. All statistics are computed in plain JavaScript, with no statistics library, and rendered into cards and tables.
4. Charts are drawn with Chart.js and re-rendered when the filter, target or theme changes.

## Usage

1. Export your results from Monkeytype (Account page, then download results as CSV).
2. Open `typing-stats.html` in a browser, or open the hosted page.
3. Click the upload box or drop your CSV onto it.
4. Use the **Test type** dropdown and **Target WPM** box to refine the analysis.

No build step or dependencies need installing. The page only needs an internet connection to load Chart.js and the font.

## Project files

```
typing-stats.html     The web app (HTML, CSS and JS in one file)
typing_analysis.py    The original Python version of the analysis
README.md             This file
```

### Running the Python version

```bash
pip install numpy pandas scipy matplotlib seaborn scikit-learn
python typing_analysis.py
```

Set `CSV_PATH` at the top of the script. It prints every statistic and saves 14 figures to a `figures/` folder. It also works in Google Colab, where it asks you to upload the CSV.

## Notes and limitations

- **Mixed test types:** a 10-word test (about 5 seconds) and a 120-second test are very different tasks. For cleaner statistics, filter to one test type.
- **Normality test:** the web app uses Jarque-Bera. The Python script uses Shapiro-Wilk.
- **Mann-Whitney:** p-values use the normal approximation with tie correction.
- **Not in the web app:** box, violin and pair plots, Isolation Forest outliers, logistic and multiple regression, and the Wilcoxon, Kruskal-Wallis, Levene and chi-square tests. These are in the Python script.
- **Word counts:** Monkeytype does not export word counts, so words are estimated as characters divided by 5.
- **Time of day:** the browser reads times in your local timezone, and the Python script uses `TIMEZONE` (default `Asia/Kathmandu`).
- **Forecasts:** predictions come from simple models fitted to your history. They are estimates, not guarantees.
