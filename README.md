# 🚀 StartupPredict - Predicting Startup Success using Machine Learning

## 📌 Overview

StartupPredict is a machine learning project designed to **predict the success or failure of startups** based on key business and financial features.

The objective is to classify startups into:
- ✅ **Successful (Acquired)**
- ❌ **Failed (Closed)**

This project demonstrates how **data-driven approaches and machine learning models** can support decision-making for investors, entrepreneurs, and policymakers.

---

## 🎯 Objectives

- Identify key factors influencing startup success
- Build predictive models using machine learning
- Compare multiple algorithms and evaluate performance
- Provide actionable insights for real-world applications

---

## 📊 Dataset Description

The dataset contains detailed information about startups, including:

- 🌍 Geographic data (city, state, latitude, longitude)
- 💰 Funding indicators:
  - Venture Capital (VC)
  - Angel funding
  - Funding rounds (A, B, C, D)
- 📈 Startup characteristics:
  - Number of participants
  - Market category
  - Top 500 indicator
- 🎯 Target variable:
  - `status` → Acquired (1) / Closed (0)

👉 The dataset includes **49 features**, combining both numerical and categorical variables.

---

## 🔍 Data Analysis & Preprocessing

### 🧹 Data Cleaning
- Removed irrelevant columns (e.g., `closed_at`)
- Handled missing values:
  - Median imputation for numerical features
  - Mode for categorical variables

### 🔄 Feature Engineering
- Binary encoding for target variable
- One-hot encoding for categorical features

### 📏 Scaling
- Standardization (Z-score)
- Min-Max normalization for funding variables

### 📊 Data Split
- 80% Training
- 20% Testing
- Cross-validation applied

---

## 🤖 Machine Learning Models

### 📌 1. Logistic Regression
- Accuracy: ~80%
- Strong baseline model
- Good interpretability

### 🌳 2. Decision Tree
- Captures non-linear relationships
- Easy to visualize and interpret

### 🧠 3. Neural Network
- Best performance overall
- Learns complex patterns in data

### 🌲 4. Random Forest
- **Best model (Accuracy ≈ 72.9%)**
- Reduces overfitting through ensemble learning :contentReference[oaicite:2]{index=2}

---

## 📈 Model Evaluation

- Confusion Matrix
- Precision / Recall / F1-score
- ROC Curve (AUC ≈ 0.80)
- Learning Curves
- Cross-validation (K-Fold)

👉 The ROC curve analysis confirms strong classification performance with good generalization :contentReference[oaicite:3]{index=3}.

---

## 🧠 Key Insights

- Funding rounds significantly impact startup success
- Imbalanced data affects prediction of successful startups
- Ensemble methods outperform simple models
- Neural networks capture complex patterns but require tuning

---

## 🔬 Advanced Techniques

- 📊 K-Means Clustering (startup segmentation)
- 🔁 K-Fold Cross-Validation
- ⚙️ Hyperparameter Tuning:
  - Grid Search
  - Random Search

---

## 🚀 Real-World Impact

This project can be used for:

- 💼 Investors → Better investment decisions
- 🚀 Entrepreneurs → Strategic planning
- 🏛️ Policymakers → Startup ecosystem support

---

## ⚠️ Limitations

- Limited dataset size
- Class imbalance
- Missing potential features (e.g., founder experience)

---

## 🔮 Future Improvements

- Feature engineering (market trends, founder background)
- Deep learning optimization
- Deployment as a web app (Streamlit / Flask)
- Integration with real-time startup data APIs

---

## 🛠️ Tech Stack & Environment

L'ensemble du pipeline de données, de l'analyse exploratoire au déploiement des modèles prédictifs, a été développé avec l'écosystème suivant :

### 🔸 Langage & Environnement
* ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) : Langage principal pour le scripting et l'analyse de données.
* ![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=google-colab&logoColor=white) : Environnement de développement Cloud utilisé pour l'entraînement GPU.

### 🔸 Manipulation & Analyse de Données
* ![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) : Nettoyage, préparation et structuration des données (DataFrames).
* ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) : Calculs numériques et opérations vectorielles.

### 🔸 Visualisation (EDA)
* ![Matplotlib](https://img.shields.io/badge/Matplotlib-013243?style=for-the-badge&logo=python&logoColor=white) : Création de graphiques statiques et diagrammes de dispersion.
* ![Seaborn](https://img.shields.io/badge/Seaborn-444444?style=for-the-badge&logo=python&logoColor=white) : Visualisation statistique avancée et matrices de corrélation.

### 🔸 Machine Learning & Deep Learning
* ![Scikit-Learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white) : Implémentation des modèles classiques (Random Forest, Logistic Regression) et prétraitement (Scaling, Encoding).
* ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white) / ![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white) : Conception et entraînement des réseaux de neurones profonds (Deep Learning).

---

## 🧠 Skills Demonstrated

- Machine Learning Modeling
- Data Preprocessing & Cleaning
- Model Evaluation & Optimization
- Feature Engineering
- Data Analysis & Visualization

---

## 💡 Motivation

This project highlights the power of machine learning in solving real-world business problems.

It reflects my strong interest in **AI, predictive modeling, and data-driven decision systems**, especially applied to high-impact domains like startups and innovation.

---

## 👨‍💻 Author

**Hamza ES-SAHLY**  
Engineering Student in Data Science & AI  

- 💼 Interested in: AI Engineering, Machine Learning, Data Systems  
- 📫 Open to internships and opportunities  

---

## 📜 License

This project is for educational and research purposes.