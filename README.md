# Flight-Price-Prediction-Using-Machine-Learning-Algorithms
✈️ Flight Price Prediction Using Machine Learning

Ever wondered why flight prices change every time you refresh the page?
This project dives deep into the science behind airline pricing and uses Machine Learning to predict flight ticket prices with high accuracy.

🚀 Project Overview

Airline ticket prices are highly dynamic — they depend on airline, route, class, duration, number of stops, and even how many days are left before departure.
In this project, we build and compare multiple machine learning regression models to accurately predict flight prices using real-world data.

Using over 300,000+ flight records, we explore patterns, perform detailed analysis, and train models that help answer one key question:

“What should the price of this flight actually be?”

📊 Dataset Details

Source: Kaggle (EaseMyTrip flight data)

Records: 300,000+

Cities Covered: Top 6 Indian metro cities

Features Include:

Airline

Source & Destination

Departure & Arrival Time

Stops

Travel Class (Economy / Business)

Duration

Days Left Before Departure

Ticket Price (Target)

🔍 What This Project Does

✔ Cleans and preprocesses large-scale real-world data
✔ Performs Exploratory Data Analysis (EDA) with visual insights
✔ Applies feature encoding & scaling
✔ Trains and compares multiple ML models
✔ Tunes hyperparameters for better performance
✔ Evaluates models using industry-standard metrics

🧠 Machine Learning Models Used

Linear Regression

Decision Tree Regressor

Random Forest Regressor 🌟

Gradient Boosting Regressor

K-Nearest Neighbours (KNN)

📌 Best Performing Model:
Random Forest Regressor achieved the highest accuracy with an R² score of ~0.98, closely followed by a tuned KNN model.

📈 Evaluation Metrics

To ensure fair comparison, models were evaluated using:

Mean Absolute Error (MAE)

Mean Squared Error (MSE)

Root Mean Squared Error (RMSE)

R² Score

These metrics helped identify which model captured pricing patterns most effectively.

💡 Key Insights Discovered

Business class tickets can be up to 5× more expensive than economy

Prices increase sharply 15–20 days before departure

Flights with more stops are generally costlier

Airline brand and flight duration significantly impact price

Last-day bookings can sometimes be surprisingly cheaper

🛠 Tech Stack

Language: Python

Libraries:

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

Platform: Google Colab / Jupyter Notebook

🎯 Why This Project Matters

This project demonstrates how machine learning can solve real-world business problems like price prediction and demand analysis.
It is useful for:

Students learning ML & Data Science

Airlines optimizing pricing strategies

Customers wanting smarter booking decisions

📌 Future Enhancements

Add real-time price prediction using APIs

Deploy as a web app using Flask / Streamlit

Include deep learning models

Extend to international flight data
