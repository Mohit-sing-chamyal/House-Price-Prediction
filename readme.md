🏠 House Price Prediction using Machine Learning

📌 Project Overview

In this project, I built a machine learning model to predict house prices using housing data.
The main goal was to understand how different factors like income, location, and housing details affect the price of a house.

This project helped me get hands-on experience with the complete machine learning workflow, from data cleaning to final prediction.

---

🚀 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

📊 Dataset

I used a housing dataset containing features such as:

- Median Income
- Ocean Proximity
- Latitude & Longitude
- Total Rooms & Bedrooms
- Population

---

🧠 Model Used

- Random Forest Regressor

I chose this model because it handles non-linear data well and gives good performance on structured datasets. It also provides feature importance, which helps in understanding the model better.

---

⚙️ Steps Performed

1. Data Preprocessing

- Handled missing values using median and mode
- Converted categorical data (ocean_proximity) into numerical form
- Cleaned and prepared the dataset

2. Data Splitting

- Split data into training and testing sets (80/20)

3. Model Training

- Trained the Random Forest model on training data

4. Evaluation

- Achieved an R² score of around 0.8
- Performed cross-validation to check model consistency

5. Feature Importance

- Found that median income is the most important feature
- Location-based features also played a significant role

6. Visualization

- Feature Importance Graph
- Actual vs Predicted Graph
- Error Distribution Graph

7. Model Saving

- Saved the trained model using joblib (.pkl file)

---

📈 Results

The model is able to predict house prices with good accuracy.
The predicted values are reasonably close to the actual values, and most errors are centered around zero, which indicates a stable model.

---

🔍 Sample Prediction

- Predicted Price: ~60,119
- Actual Price: ~47,700

---

📁 Project Structure

- house-price-prediction.ipynb
- housing.csv
- House_price_model.pkl

---

🎯 Future Improvements

- Hyperparameter tuning
- Trying other models like Linear Regression or XGBoost
- Building a simple web app for user input

---

💡 Conclusion

This project gave me a solid understanding of how machine learning models are built and evaluated in practice.
It also helped me understand the importance of data preprocessing and feature analysis in improving model performance.

---
