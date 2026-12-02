# Peru Taxi Trips: Exploratory Data Analysis & Product Metrics

## 📌 Project Overview
This project explores operational and user behavior data from a ride-hailing service in Peru. The main objective is to merge fragmented trip records, evaluate service quality through user/driver ratings, analyze pickup wait times and driver delays on scheduled rides, and analyze temporal demand patterns alongside Monthly Active Users (MAU).

## 📊 Dataset Description
The analysis combines three separate datasets (`23,111` total records across `19` features):
* `passengers.csv` — user-side order details (platform, order type, user ID, pickup coordinates, driver ratings).
* `drivers.csv` — driver-side trip logs (driver/car IDs, arrival and drop-off timestamps, trip status, rider ratings).
* `taxi_2.csv` — combined trip records for additional rides.

## 🛠 Tech Stack
* **Python 3**
* **Pandas** (data merging, cleaning, datetime manipulation, cohort/metric aggregation)
* **Matplotlib & Seaborn** (data visualization, distribution & time-series analysis)

## 🔍 Key Findings & Insights

### 1. Platform Performance & Order Status
* **iPhone leads in order volume**, accounting for **42.4%** of all trips, followed by **Web (33.2%)** and **Android (21.4%)**.
* Across all platforms, `drop off` is the dominant trip outcome, though cancellation rates (`rider cancel`) remain noticeably higher on iPhone and Web due to larger overall traffic.

### 2. Service Quality (Ratings Distribution)
* **Drivers are much more generous with ratings than passengers:** drivers gave a 5-star rating in **87.1%** of trips (with only **2.3%** zero ratings), whereas passengers rated drivers 5 stars in **58.8%** of trips and gave 0 stars in **14.3%** of cases.

### 3. Pickup Wait Time & Driver Punctuality
* The overall **median wait time** from order creation to car arrival is **5 minutes**.
* Analysis of pre-booked (`reserved`) rides revealed a specific driver (`driver_id: 406921adcca37705ef527b4246c0cfea`) with the highest number of late arrivals (**67 delays**).
* **Context:** Further investigation showed this driver was delayed on **18.5%** of their pre-booked rides and ranked among the top 5 most active drivers overall (`1,075` total trips, `363` reserved), indicating a combination of high workload and scheduling overlap rather than isolated incidents.

### 4. Seasonality & User Activity (MAU)
* **Weekly Seasonality:** Demand peaks on Mondays and weekends, while **Wednesday** has the lowest volume of taxi orders.
* **Monthly Trends & MAU:** Monthly Active Users (`MAU`) demonstrated consistent, steady growth throughout the entire year — increasing more than fivefold from **102** users in January to **569** users in December.

## 📂 Repository Structure
* `peru_taxi_analysis.ipynb` — Jupyter Notebook containing full data preprocessing, exploratory analysis, visualizations, and metric calculations.
* `README.md` — Project documentation and key analytical takeaways.
