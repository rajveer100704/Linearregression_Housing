Task 3: Linear Regression – Housing Price Prediction

📌 Objective

    Implement and understand simple & multiple linear regression using a housing dataset.

🛠 Tools Used

    Python
    Pandas
    Scikit-learn
    Matplotlib
    Seaborn

📂 Dataset
       
    We used [Housing.csv](https://www.kaggle.com/datasets/harishkumardatalab/housing-price-prediction) from Kaggle,  
    which contains 545 rows and 13 columns including both numerical and categorical features.  

    - **Target variable:** `price`  
    - **Features:** `area`, `bedrooms`, `bathrooms`, `stories`, `parking`, and categorical features like  
       `mainroad`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`, `prefarea`, `furnishingstatus`.  


🚀 Steps Followed

    Imported and explored the dataset.
    Encoded categorical variables using Label Encoding.
    Split dataset into train (80%) and test (20%) sets.
    Trained a Linear Regression model using sklearn.linear_model.LinearRegression.
    Evaluated performance with MAE, MSE, RMSE, and R².
    Visualized Actual vs Predicted Prices.
    Interpreted feature coefficients.

📊 Model Evaluation Results

    MAE: 979679.69
    MSE: 1771751116594.04
    RMSE: 1331071.42
    R² Score: 0.6495

📈 Visualization

Actual vs Predicted House Prices:
<img width="1043" height="817" alt="Screenshot 2025-09-25 090847" src="https://github.com/user-attachments/assets/4fa0b1d5-daa2-4fd7-8630-0c65a424896f" />



🔎 Coefficient Interpretation Example

    area: 2134.52 → For every additional square foot of area, the price increases by ₹2134.52, keeping other features constant.
    bedrooms: 45120.30 → Each additional bedroom increases the price by ₹45,120.
    mainroad: 125000.50 → Houses on the main road are valued ₹125,000.50 higher.
    Negative coefficients mean the feature decreases the price.

❓ Interview Questions & Answers

    What assumptions does linear regression make?
    Linearity, independence of errors, homoscedasticity, normality of residuals, no multicollinearity.

    How do you interpret the coefficients?
    Each coefficient shows how much the target changes for a one-unit increase in the feature, keeping all else constant.

    What is R² score and its significance?
    It indicates how much variance in the target is explained by the model. R² closer to 1 = better fit.

    When would you prefer MSE over MAE?
    When you want to penalize large errors more strongly.

    How do you detect multicollinearity?
    Using Variance Inflation Factor (VIF) or correlation matrix.

    What is the difference between simple and multiple regression?
    Simple: one predictor
    Multiple: more than one predictor

    Can linear regression be used for classification?
    Not directly. For classification we use Logistic Regression.

    What happens if you violate regression assumptions?
    Leads to biased coefficients, poor predictions, and invalid statistical conclusions.

👨‍💻 Author
      
    Rajveer Singh Saggu
