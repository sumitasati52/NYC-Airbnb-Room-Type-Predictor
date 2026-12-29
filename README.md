# 🏙️ NYC Airbnb Room Type Predictor
### Machine Learning | Classification | Data Science | Python

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Machine%20Learning-Classification-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Dataset-NYC%20Airbnb-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Development-success?style=for-the-badge" />
</p>

---

## 📌 Project Overview

**NYC Airbnb Room Type Predictor** is a Machine Learning classification project that focuses on analyzing Airbnb listing data from New York City and predicting the type of accommodation.

Using the **AB_NYC_2019 dataset**, this project explores how different listing characteristics can be used to understand and classify Airbnb room types.

The project follows a hands-on approach to Machine Learning, emphasizing data exploration, preprocessing, feature analysis, and classification techniques.

### 🎯 Project Objectives

- Analyze Airbnb listings across New York City.
- Explore relationships between listing features and room types.
- Perform data cleaning and preprocessing.
- Understand important factors influencing room-type classification.
- Develop a classification approach to predict accommodation categories.
- Strengthen practical Machine Learning and Python skills.

---

## 🧠 Machine Learning Workflow

```mermaid
flowchart TD
    A["🏙️ NYC Airbnb Dataset"] --> B["📥 Data Collection"]
    B --> C["🔍 Exploratory Data Analysis"]
    C --> D["🧹 Data Cleaning"]
    D --> E["⚙️ Data Preprocessing"]
    E --> F["📊 Feature Analysis"]
    F --> G["🤖 Classification Model"]
    G --> H["🎯 Room Type Prediction"]
    H --> I["📈 Model Evaluation"]

    style A fill:#2563eb,color:#fff
    style G fill:#7c3aed,color:#fff
    style H fill:#059669,color:#fff
```

---

## 📂 Dataset Information

**Dataset:** AB_NYC_2019.csv

**Source:** NYC Airbnb Open Data

The dataset contains Airbnb listing information from New York City.

### Important Features

| Feature | Description |
|---|---|
| id | Unique listing identifier |
| name | Name of the Airbnb listing |
| host_id | Unique host identifier |
| neighbourhood_group | NYC borough |
| neighbourhood | Specific neighbourhood |
| latitude | Geographic latitude |
| longitude | Geographic longitude |
| room_type | Accommodation category (Target) |
| price | Listing price |
| minimum_nights | Minimum nights required |
| number_of_reviews | Total reviews |
| reviews_per_month | Average monthly reviews |
| availability_365 | Availability throughout the year |

### 🎯 Target Variable

The prediction target is `room_type`.

The dataset contains three major accommodation categories:

- 🏠 Entire home/apt
- 🛏️ Private room
- 🚪 Shared room

---

## ⚙️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| NumPy | Numerical computations |
| Pandas | Data manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Development environment |
| Machine Learning | Classification |

---

## 🔬 Project Implementation

The project follows these major stages:

**1. Data Loading**
- Load the NYC Airbnb dataset.
- Understand dataset dimensions and structure.
- Examine available features.

**2. Exploratory Data Analysis (EDA)**
- Analyze room-type distribution.
- Explore pricing patterns.
- Investigate neighbourhood-based listing trends.
- Identify patterns and relationships.

**3. Data Preprocessing**
- Handle missing values.
- Remove irrelevant information where appropriate.
- Prepare categorical and numerical features.
- Prepare data for classification.

**4. Classification**
- Develop a classification approach.
- Learn relationships between input features and room types.
- Generate room-type predictions.

**5. Model Evaluation**
- Evaluate classification performance.
- Analyze prediction results.
- Identify possible areas for improvement.

---

## 🏗️ Project Architecture

```mermaid
flowchart LR
    A["📁 Dataset"] --> B["🐍 Python"]
    B --> C["📊 Data Analysis"]
    C --> D["🧹 Preprocessing"]
    D --> E["🧠 Classification"]
    E --> F["🎯 Predictions"]
    F --> G["📈 Evaluation"]

    style A fill:#1d4ed8,color:#fff
    style E fill:#7c3aed,color:#fff
    style F fill:#047857,color:#fff
```

---

## 🚀 Getting Started

Follow these instructions to explore the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/sumitasati52/NYC-Airbnb-Room-Type-Predictor.git
```

### 2. Navigate to the Project

```bash
cd NYC-Airbnb-Room-Type-Predictor
```

### 3. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 4. Extract Dataset

Extract the `AB_NYC_2019.csv.zip` archive into your project directory.

### 5. Open the Notebook

Extract the notebook/project archive and launch Jupyter:

```bash
jupyter notebook
```

Open the relevant notebook to explore the implementation.

---

## 📊 Expected Learning Outcomes

Through this project, the key learning areas include:

- Practical understanding of classification problems.
- Working with real-world datasets.
- Exploratory Data Analysis.
- Data preprocessing and feature engineering.
- Understanding categorical and numerical variables.
- Developing Machine Learning workflows.
- Evaluating classification performance.

---

## 🔮 Future Improvements

- Experiment with multiple classification algorithms.
- Improve feature selection and engineering.
- Perform hyperparameter optimization.
- Compare model performance using evaluation metrics.
- Develop an interactive prediction interface.
- Deploy the trained model as a web application.

---

## 👨‍💻 Author

**Sumit Asati**

🎓 B.Tech | Artificial Intelligence & Machine Learning

📍 Bhopal, Madhya Pradesh, India

<p>
<a href="https://github.com/sumitasati52">
<img src="https://img.shields.io/badge/GitHub-Sumit%20Asati-black?style=for-the-badge&logo=github" />
</a>
<a href="https://www.linkedin.com/in/sumit-asati-56832a398">
<img src="https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin" />
</a>
</p>

---

## ⭐ Support

If you find this project interesting or useful:

- Give this repository a ⭐ Star.
- Explore the implementation.
- Share your feedback and suggestions.

**Building practical AI & ML solutions, one project at a time! 🚀**

---

<p align="center">
  <b>Made with ❤️ by Sumit Asati</b>
  <br/>
  <i>Turning Data into Intelligent Predictions.</i>
</p>
