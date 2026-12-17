# Predicting Dengue Cases in Dhaka

A data analysis and machine learning project in Python that looks at **which factors are linked to dengue in Dhaka** and builds a model to predict whether a patient has dengue.

This was a team course project (Python for Visualization, HSE University, Dec 2024). I did the full analysis in this notebook: data cleaning, encoding, exploratory analysis, modeling, evaluation and interpretation.

**Tools:** Python, pandas, Matplotlib, seaborn, scikit-learn (logistic regression)

---

## 🎯 Goal
- Find which demographic (age, gender) and environmental (area type, house type) factors relate to dengue.
- Check how useful the medical tests **NS1, IgG and IgM** are for prediction.
- Build a simple, explainable model and suggest where public health work should focus.

## 📊 Data
`dataset.csv` has **1,000 patient records from areas of Dhaka** with 10 columns:

| Column | Meaning |
|---|---|
| Gender, Age | Patient details |
| NS1, IgG, IgM | Dengue test results (1 = positive, 0 = negative) |
| Area, AreaType, HouseType, District | Where the patient lives (Developed / Undeveloped area; Building / Tinshed / Other house) |
| Outcome | 1 = dengue, 0 = no dengue |

The classes are well balanced: 533 dengue and 467 non-dengue cases. There are no missing values.

## 🛠️ Method
1. **Cleaning:** checked for missing values and data types.
2. **Encoding:** turned Gender and AreaType into 0/1 and HouseType into one-hot columns.
3. **Scaling:** scaled Age to 0–1 with MinMaxScaler.
4. **Exploratory analysis:** looked at the target balance, age vs outcome, gender and area type vs outcome, and a correlation heatmap.
5. **Model:** logistic regression on NS1, IgG, IgM and Age, with an 80/20 train/test split.
6. **Evaluation:** accuracy, precision, recall, F1, confusion matrix and 5-fold cross-validation.

## 🔍 Key findings
- **NS1 and IgG almost fully decide the outcome.** Each has a 0.97 correlation with Outcome. In this data, every patient with a positive NS1 or IgG test is a dengue case, and every patient with both negative is not.
- Because of that, the model separates the test set perfectly. **This shows the label is closely tied to the test results. It doesn't mean the model is "perfect".** A more useful next model would predict dengue risk *before* testing, using only age, location and housing.
- **Age, gender, IgM, area type and house type have very weak links** to dengue here. Undeveloped areas show a slightly higher dengue rate (55%) than developed areas (51%), but the difference is small.
- **Public health takeaway:** fast NS1/IgG testing is the most reliable way to confirm cases. Prevention can be spread across all ages and both genders, with some extra attention to undeveloped areas.

## 📈 Charts

| Correlation heatmap | Feature importance |
|---|---|
| ![Correlation heatmap](images/correlation_heatmap.png) | ![Feature importance](images/feature_importance.png) |

| Dengue vs no dengue | Confusion matrix |
|---|---|
| ![Outcome distribution](images/outcome_distribution.png) | ![Confusion matrix](images/confusion_matrix.png) |

## ⚠️ Limitations
- The data has no weather, rainfall, mosquito or income information, which matter a lot for dengue spread.
- It only covers Dhaka.
- The strong link between the test results and the label makes the model's score look higher than it would on a real "risk before testing" problem.

## ▶️ How to run
```bash
git clone https://github.com/mahmudraonak/dengue-prediction-dhaka.git
cd dengue-prediction-dhaka
pip install pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook Predicting_Dengue_Cases_in_Dhaka.ipynb
```
Or open the notebook in **Google Colab** and upload `dataset.csv` there.

## 📁 Files
- `Predicting_Dengue_Cases_in_Dhaka.ipynb`: the full analysis with explanations
- `dataset.csv`: the data
- `images/`: charts used in this README
- `docs/Project_Report.pdf`: the written project report
- `docs/Predicting_Dengue_Cases_in_Dhaka.pptx`: presentation slides

---
**Author:** Md Mahmud Hasan · [LinkedIn](https://www.linkedin.com/in/mahmud-hasan-3010) · [GitHub](https://github.com/mahmudraonak)
