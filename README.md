# Bangalore Home Price Prediction

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression-green)
![Framework](https://img.shields.io/badge/Framework-Flask-red)
![Frontend](https://img.shields.io/badge/Frontend-HTML%2FCSS%2FJS-orange)

A robust machine learning web application that predicts real estate prices in Bangalore, India. This project demonstrates an end-to-end data science pipeline, from data cleaning and model building to deploying a full-stack web application.

## 🚀 Live Demo

**[Link to your live demo if applicable]**

## 🧠 Model & Methodology

This project uses a supervised learning approach to solve a regression problem.

### Algorithm

The core model is built using **Linear Regression**, selected after rigorous performance comparison with other algorithms like Lasso and Decision Tree Regressor using GridSearchCV.

- **Best Model**: Linear Regression
- **Accuracy Score**: ~84.8% (on test data)
- **Cross-Validation**: Consistent >80% accuracy across 5-fold cross-validation.

### Features Used

The model predicts price based on the following key features:

1.  **Location**: One-hot encoded categorical variable (covering major localities in Bangalore).
2.  **Total Square Feet**: The total area of the property.
3.  **BHK** (Bedrooms, Hall, Kitchen): Number of bedrooms.
4.  **Bathrooms**: Number of bathrooms.

### Workflow

1.  **Data Cleaning**: Handled missing values, removed outliers (e.g., properties with unusual price per sqft or bedroom size).
2.  **Feature Engineering**: Created new metrics like price per sqft for outlier detection; dimensional reduction for location.
3.  **Model Selection**: Utilized `GridSearchCV` to tune hyperparameters and select the best algorithm.
4.  **Export**: Saved the trained model (`.pickle`) and column structure (`.json`) for the Flask server.

## 🛠️ Tech Stack

- **Language**: Python
- **Libraries**: Pandas, NumPy, Scikit-learn, Matplotlib
- **Server**: Flask (Python Microframework)
- **Frontend**: HTML5, CSS3, JavaScript
- **Deployment**: Nginx, Gunicorn (Ready for AWS EC2)

## 📂 Project Structure

```
├── 📁 client
│   ├── 🌐 about.html
│   ├── 🎨 app.css
│   ├── 🌐 app.html
│   └── 📄 app.js
├── 📁 model
│   ├── 📄 banglore_home_prices_model.pickle
│   ├── ⚙️ columns.json
│   └── 📄 property_price_prediction.ipynb
├── 📁 server
│   ├── 📁 artifacts
│   │   ├── 📄 banglore_home_prices_model.pickle
│   │   └── ⚙️ columns.json
│   ├── 📄 requirements.txt
│   ├── 🐍 server.py
│   └── 🐍 util.py
└── 📝 README.md
```

## 👨‍💻 Developer

**Devkumar Patel**

- **Portfolio**: [devkumarpatel.vercel.app](https://devkumarpatel.vercel.app)

- **LinkedIn**: [Devkumar Patel](https://www.linkedin.com/in/devp1866)

---

_If you find this project useful, please give it a ⭐️ on GitHub!_
