Energy Demand Forecasting with XGBoost & LSTM ⚡📈

Over the past few days, I worked on a real-world, multi-year energy demand dataset to forecast future consumption patterns. This project helped me combine traditional ML and deep learning approaches, while exploring time series techniques in depth.

🔍 Key Stages:
1️⃣ Data Understanding & Cleaning – Processed a massive multi-GB raw .txt dataset into a structured time-series format.
<img width="676" height="304" alt="Screenshot 2025-08-11 at 12 56 51 PM" src="https://github.com/user-attachments/assets/e610870e-a362-4c91-9847-b8c4ecc67307" />

2️⃣ Exploratory Data Analysis (EDA) –
	•	Identified strong seasonal peaks in demand between June–September.
 
 <img width="679" height="366" alt="Screenshot 2025-08-11 at 1 13 04 PM" src="https://github.com/user-attachments/assets/95f600a7-d71e-481b-9c2a-7655d08f8b4b" />

 •	Most hourly demand was concentrated between 12 PM and 10 PM.
3️⃣ Feature Engineering – Created lag features, rolling averages, and time-based features (month, hour) to capture temporal dependencies.
<img width="678" height="366" alt="Screenshot 2025-08-11 at 1 16 12 PM" src="https://github.com/user-attachments/assets/231fef7d-6e46-4e41-80ac-e5356a9a88b5" />

4️⃣ Modeling –
	•	XGBoost: RMSE ≈ 5008, MAE ≈ 2874
	•	LSTM (Deep Learning): RMSE ≈ 6451, MAE ≈ 4095
5️⃣ Insights – XGBoost performed slightly better here due to dataset characteristics, but LSTMs offer strong potential in capturing long-term patterns in more complex time series.
<img width="1117" height="482" alt="Screenshot 2025-08-11 at 7 08 01 PM" src="https://github.com/user-attachments/assets/132ca1ce-ff4f-4369-9889-297cc0028d82" />

💡 Key Takeaways:
	•	EDA is the foundation – spotting seasonality early guided model choice.
	•	Feature engineering for time series (lags, rolling windows) is critical.
	•	Traditional ML can still outperform deep learning in certain structured datasets.

📌 This project strengthened my skills in:
	•	Time series forecasting (classical & deep learning)
	•	Large dataset processing
	•	Data visualization for seasonal and trend patterns
