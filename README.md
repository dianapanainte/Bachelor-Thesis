# WTA Tennis Match Outcome Prediction

**Bachelor's Thesis** - An end-to-end machine learning system and Django web application for predicting Women's Tennis Association (WTA) match outcomes.

The project combines historical match feature engineering, multiple machine learning architectures (Logistic Regression, Artificial Neural Networks, and Graph Neural Networks), a Stacking Ensemble meta-model, WTA web scraping, and an interactive Django dashboard where users can simulate matchups between 698 WTA players.

---

## Tech Stack

- **Machine Learning:** Python 3.12, TensorFlow / Keras, scikit-learn, PyTorch, DGL, pandas, NumPy, joblib
- **Data Visualization:** Matplotlib, Seaborn
- **Web Scraping:** Selenium, BeautifulSoup
- **Web Application:** Django 5, SQLite, HTML/CSS/JavaScript

---

## Repository Structure

```text
├── data_preprocessing/          # CSV cleaning and initial database ingestion scripts
├── data_scraping/               # Selenium & BeautifulSoup scrapers for wtatennis.com + JSON data
├── eda/                         # Exploratory data analysis plots (height, rank by age, surface)
├── experiments/                 # Early ANN prototypes and feature-testing scripts
├── models/
│   ├── ensemble/                # Stacking meta-model training, saved weights/scalers/encoders & inference
│   ├── gnn/                     # Graph Neural Network link-prediction experiments (PyTorch + DGL)
│   ├── logistic_regression/     # Logistic Regression models, feature scripts & confusion matrix plots
│   └── neural_networks/         # Keras ANN models (with validation & tournament context)
├── web_app/
│   └── tennis_dashboard/        # Django web application (dashboard, auth, SQLite DB & templates)
└── README.md
```

---

## Getting Started (Running the Web App Locally)

### Prerequisites
- **Python 3.12** (recommended for compatibility with TensorFlow 2.16 / Keras 3.3 and scikit-learn 1.4 used by the saved models)

### Installation & Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/dianapanainte/Bachelor-Thesis.git
   cd Bachelor-Thesis
   ```

2. **Create and activate a Python 3.12 virtual environment:**
   ```bash
   python3.12 -m venv .venv
   source .venv/bin/activate      # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install django==5.0.6 tensorflow-cpu==2.16.2 keras==3.3.3 scikit-learn==1.4.1.post1 pandas joblib "numpy<2"
   ```

4. **Start the Django development server:**
   ```bash
   python web_app/tennis_dashboard/manage.py runserver
   ```

5. Open **http://127.0.0.1:8000/** in your browser, create an account via **Sign Up**, and start predicting matches.

---

## Future Improvements

- Automate periodic WTA ranking and tournament scraping to keep player statistics up to date.
- Containerize the application with Docker for one-command deployment.
