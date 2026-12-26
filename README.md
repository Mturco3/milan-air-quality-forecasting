# Milan Air Quality: NO₂ and Weather

> Hourly NO₂ in central Milan (January-June 2025) from the OpenAQ and Open-Meteo REST APIs: how much of it can weather and the time of day explain?

## TL;DR
- **Problem:** NO₂ is a traffic-related pollutant with health effects. Can hourly NO₂ in Milan be estimated from same-hour weather, and does the daily and weekly traffic cycle add information?
- **Approach:** download hourly air quality from OpenAQ (7 monitoring locations within 5 km of the city centre) and hourly weather from Open-Meteo, merge them into one city-level series, explore it, then fit Linear Regression, Random Forest and Gradient Boosting on a chronological train-test split (test: June 6-30, 2025).
- **Result:** weather alone does not generalise to the unseen month (R² below 0 for every model). Adding hour of day and day of week lifts Gradient Boosting to **R² 0.25 and MAE 6.45 µg/m³**, against MAE 11.18 for a mean baseline.
- **Stack:** Python, REST APIs (openaq, openmeteo-requests), pandas, scikit-learn, matplotlib, Jupyter.

## Demo
![Mean NO₂ by hour of day and by day of week](Images/temporal_patterns.png)

Mean NO₂ peaks at 9:00 (37.8 µg/m³), falls to its daily minimum at 16:00 (17.2 µg/m³) and rises again towards midnight. Over the week it rises from Monday to Friday and is lowest on Sunday. The dashed lines mark 8:00 and 18:00 for reference. The full analysis is in [notebooks/air_quality_analysis.ipynb](notebooks/air_quality_analysis.ipynb).

## Data
The data is not stored in the repo: the notebook downloads it from two public APIs and saves it to `data/` (gitignored).

| Source | Content | Size |
|--------|---------|------|
| [OpenAQ API v3](https://docs.openaq.org/) | Hourly NO₂, O₃, CO, PM2.5, PM10 from 5 ARPA Lombardia reference stations and 2 low-cost sensors within 5 km of 45.46427°N, 9.18951°E. Needs a free API key. | 67,578 rows (`data/raw/data_air_quality_milan.csv`) |
| [Open-Meteo archive API](https://open-meteo.com/en/docs/historical-weather-api) | Hourly temperature (°C), relative humidity (%), wind speed (m/s), precipitation (mm) for the same point. No key needed. | 4,344 hours (`data/raw/data_weather_milan.csv`) |

Measurements from several sensors for the same pollutant and hour are averaged into one city-level value. After merging on local time (Europe/Rome), the dataset has **2,347 hours** (`data/processed/data_weather_air_quality_milan.csv`). OpenAQ coverage is sparse from January to March (about four to five observed hours per day at the reference stations), so only 431 of those hours fall in the first three months.

## Approach
1. **Retrieval:** query OpenAQ for every sensor at the 7 locations, paging through all hourly measurements (1,000 per call, one call per second for the rate limit), and Open-Meteo for the same period; save both to `data/raw/`.
2. **Cleaning and merging:** convert UTC to local time, average sensors per pollutant and hour, keep PM2.5, O₃, NO₂, CO and PM10, drop hours with more than two missing pollutants, inner-join with the weather and fill the few remaining gaps (forward, then backward fill).
3. **Exploration:** distributions, correlations, monthly trends, 24-hour and 7-day rolling averages, NO₂ by hour of day and day of week.
4. **Modelling:** predict hourly NO₂ from temperature, humidity, wind speed and precipitation with Linear Regression, Random Forest and Gradient Boosting, evaluated on a chronological 80/20 split (train January 1 to June 6, test June 6 to 30). A random split is run only for comparison. A second set of models adds one-hot hour of day and day of week.

## Results
Chronological split, test period June 6-30, 2025 (470 hours). The baseline always predicts the training mean of NO₂.

| Model | R² weather only | MAE weather only (µg/m³) | R² weather + time | MAE weather + time (µg/m³) |
|-------|-----------------|--------------------------|-------------------|----------------------------|
| Linear Regression | -0.60 | 10.01 | -0.40 | 9.63 |
| Random Forest | -0.22 | 7.98 | 0.07 | 6.98 |
| Gradient Boosting | -0.08 | 7.78 | **0.25** | **6.45** |
| Mean baseline | -0.42 | 11.18 | - | - |

- **Weather only:** the tree ensembles reduce the absolute error compared with the baseline, but no model explains the variance within June. June is much warmer than the training period (mean 27.3 °C versus 14.3 °C) and has lower NO₂ (20.6 versus 27.4 µg/m³), so all models under-predict it on average.
- **Random split for comparison:** the same weather-only models reach R² 0.27 (Linear Regression), 0.37 (Random Forest) and 0.38 (Gradient Boosting), because neighbouring hours fall in both training and test sets. A random split would overstate the results.
- **Weather + time:** the daily and weekly cycle improves every model; Gradient Boosting gives the best result in the notebook.
- **Exploration:** NO₂ falls from about 40 µg/m³ in January-February to 20 µg/m³ in June while ozone rises from 8 to 99 µg/m³; ozone and temperature have r = 0.78, NO₂ and ozone r = -0.63. In the linear model, each additional m/s of wind lowers predicted NO₂ by about 3.3 µg/m³ and each additional °C by about 1.2 µg/m³.

## How to run
You need your own free OpenAQ API key to download the data: create a free account on [OpenAQ](https://openaq.org) and copy the API key from your account settings. Open-Meteo needs no key.

```bash
git clone https://github.com/Mturco3/milan-air-quality-forecasting.git
cd milan-air-quality-forecasting
python -m venv .venv
.venv\Scripts\activate            # Windows; on macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env            # Windows; on macOS/Linux: cp .env.example .env
```

Open `.env` and insert your key after `OPENAQ_API_KEY=`. Then run the notebook, which downloads the data (a few minutes, because of the OpenAQ rate limit), runs the analysis and saves the figures to `Images/`:

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/air_quality_analysis.ipynb
```

Once the CSV files exist in `data/raw/`, the API cells (Section 1) can be skipped when re-running the analysis interactively.

## Project structure
```
notebooks/air_quality_analysis.ipynb  # data retrieval, cleaning, exploration and models
Images/                               # figures saved by the notebook
data/raw/                             # API downloads (created by the notebook, gitignored)
data/processed/                       # merged hourly dataset (created by the notebook, gitignored)
.env.example                          # template for the OpenAQ API key
requirements.txt
```

## Limitations and next steps
- **Data coverage:** OpenAQ has few observations for January-March 2025, so the winter part of the series rests on fewer hours than the spring part.
- **One test period:** the scores come from a single chronological split whose test month is warmer than the training data; they measure extrapolation to a new season as much as prediction.
- **No emission data:** there are no traffic counts or emission estimates; hour of day and day of week are only rough proxies for traffic.
- **Few features and one city-level series:** four weather variables, no lagged values, and all sensors averaged into one value per hour, which hides differences between traffic and background sites.
- **Next steps:** add wind direction, boundary layer height and lagged values to build a real 24-hour forecast, evaluate with rolling-origin cross-validation over a full year, and model the reference stations separately.

## Authors
Michele Turco, Data Science in Action course project (LUISS, 2026).

## License
No license has been chosen yet.
