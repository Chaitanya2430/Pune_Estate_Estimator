# 🏠 Pune House Price Prediction Web App

An end-to-end web application that estimates house prices in Pune using a multiple linear regression model. Enter a few property details and get an estimated price instantly.

🔗 **Live Demo:** [https://college-project-1222.onrender.com/](https://college-project-1222.onrender.com/)

> ⏳ The demo is hosted on Render. If it hasn't been used for a while, the first load may take up to a minute while the server wakes up.

---

## 📊 Overview

This project applies machine learning (regression) to real estate data. It was trained on 1,200+ Pune property records and wrapped in a simple web interface, so anyone can get a quick price estimate without touching code.

## 🚀 Features

- **Simple web interface:** enter property details and get a prediction
- **Machine learning backend:** multiple linear regression model trained on Pune real estate data
- **Instant results:** predictions are generated in real time
- **Data analysis:** exploratory analysis and visualisations in a Jupyter Notebook (Matplotlib)
- **Deployed online:** live on Render

## 🧮 Model Inputs

| Feature | Description |
|---|---|
| Location | Locality in Pune |
| BHK | Number of bedrooms |
| Bathrooms | Number of bathrooms |
| Area | Total area in sq. ft. |

## 🛠️ Tech Stack

- **Language:** Python
- **ML / Data:** scikit-learn, pandas, NumPy, Matplotlib **[confirm]**
- **Frontend:** HTML, CSS, JavaScript
- **Backend:** **[Flask / FastAPI, whichever you used]**
- **Deployment:** Render

## 📂 Project Structure

```
Pune_Estate_Estimator/
├── Pune_estate_estimator/
│   ├── model/              # Notebook and trained model
│   ├── app/                # Web application files
│   └── requirements.txt    # Dependencies
└── README.md
```

**[Edit this tree to match your actual folders.]**

## 🕹️ How to Use (Live Version)

1. Open the [live app](https://college-project-1222.onrender.com/)
2. Enter the property details: location, BHK, bathrooms and area in sq. ft.
3. Click **[exact button name, e.g. "Predict Price"]**
4. View the estimated price

## 💻 Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/Chaitanya2430/Pune_Estate_Estimator.git
cd Pune_Estate_Estimator/Pune_estate_estimator

# 2. Install dependencies
pip install -r requirements.txt

# 3. Start the app
python [your main file, e.g. app.py]
```

Then open `http://localhost:5000` **[or the port your app uses]** in your browser.

## 📈 Model Performance

- **Algorithm:** Multiple Linear Regression
- **Dataset:** 1,200+ Pune property records
- **Test score:** **[R² = ____, MAE/RMSE = ____: only the real numbers you measured]**

## ⚠️ Limitations

- Covers Pune only
- Linear model, so it can't capture every non-linear pricing pattern
- Doesn't account for building age, amenities or market changes
- Edge case testing is still in progress

## 🔮 Future Improvements

- Try Random Forest / Gradient Boosting models
- Add more features and a larger dataset
- Improve input validation and error handling

## 👤 Author

**Chaitanya Rathod**
- LinkedIn: [chaitanya-rathod](https://www.linkedin.com/in/chaitanya-rathod-5909a5257)
- Email: chaitanyarathod30@gmail.com
