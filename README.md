# ✈️ Atlanta (ATL) Flight Delays & US Passenger Traffic Analysis (2023)

## 📌 Project Overview
This project performs data cleaning, datetime transformation, and exploratory data analysis (EDA) on 2023 flight departure records from **Hartsfield–Jackson Atlanta International Airport (ATL)** alongside daily US air passenger volumes. Using Python (`pandas` and `matplotlib`), the notebook calculates departure delays, identifies weekly delay patterns, and explores correlations with national passenger traffic.

## 📂 Repository Structure
* **`flights-delays-project-clean (6).ipynb`** — Main Jupyter Notebook containing data preprocessing, delay calculations, day-of-week aggregations, visualizations, and passenger traffic analysis.
* **`flights.csv`** — Dataset of 5,000 flights departing from `ATL` in 2023 (`scheduled`, `actual`, `carrier`, `flight`, `tailnum`, `origin`, `dest`, `air_time`, `distance`).
* **`departures-check-point.tsv`** — Processed checkpoint file exported from the notebook containing cleaned timestamps, calculated `delay` durations, `is_late` flags, and `day_name`.
* **`us-daily-passengers.csv`** — Daily US air passenger volume dataset (`date`, `num_passengers`) for 2023.

## 🔍 Methodology & Key Findings
1. **Data Cleaning & Feature Engineering:**
   * Converted string timestamps (`scheduled` and `actual`) into `datetime64[ns]` objects.
   * Computed exact departure delay (`actual - scheduled`) and flagged flights delayed by **more than 15 minutes (900 seconds)** (`is_late`).
   * Extracted departure day names (`Sun`–`Sat`) and exported the intermediate table to `departures-check-point.tsv`.
2. **Flight Delay Rates by Day of Week (`ATL`):**
   * **Sunday:** 23.38% (Highest delay rate)
   * **Friday:** 22.59%
   * **Thursday:** 20.94%
   * **Monday:** 20.19%
   * **Saturday:** 18.56%
   * **Wednesday:** 16.69%
   * **Tuesday:** 15.42% (Lowest delay rate)
3. **Passenger Volume Integration:**
   * Loaded `us-daily-passengers.csv` to compare daily national passenger throughput against flight delay trends.

## 🛠️ Technologies Used
* **Python 3** (Google Colab / Jupyter Notebook)
* **Pandas** — Datetime parsing, vectorized `eval()` calculations, `groupby()` aggregations
* **Matplotlib** — Bar chart visualization of delay percentages by day of the week

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/hsnovasma091-svg/flights-delays-project.git
   cd flights-delays-project
