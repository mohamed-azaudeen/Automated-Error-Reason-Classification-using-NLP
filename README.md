# Automated-Error-Reason-Classification-using-NLP

This project automates the classification of error reasons in logistics booking data using **Natural Language Processing (NLP)** and **Machine Learning**. It processes raw Excel files containing error texts, predicts standardized error reasons, categorizes them into business areas, and generates structured reports for analysis.

---

## 🚀 Features
- **Error Reason Prediction**  
  Uses TF-IDF vectorization and cosine similarity to map raw error texts to predefined reason codes.

- **Machine Learning Classification**  
  Trains a Logistic Regression model to improve prediction accuracy for unseen error texts.

- **Categorization**  
  Maps predicted error reasons into broader business categories (e.g., Equipment, Routing, Inland).

- **Excel Automation**  
  - Saves enriched data with predicted error reasons (`asia_tfidv.xlsx`).  
  - Splits categorized data by area into separate sheets (`asia_areas_reasons.xlsx`).  
  - Generates a consolidated error report (`Asia_Error_report.xlsx`) with error code counts and classifications.

- **Visualization**  
  Produces a confusion matrix heatmap to evaluate model performance.

---

## 📂 Workflow
1. **Input File**  
   - `Japan and southeast BOBA 40 to 45.xlsx`  
   Must contain an `Errortext` column.

2. **Processing Steps**  
   - Apply TF-IDF + cosine similarity to assign closest reason codes.  
   - Train/test Logistic Regression model for classification.  
   - Categorize error reasons into business areas.  
   - Save outputs into structured Excel files.

3. **Output Files**  
   - `asia_tfidv.xlsx` → Error texts with predicted reason codes.  
   - `asia_areas_reasons.xlsx` → Categorized data split by area.  
   - `Asia_Error_report.xlsx` → Final consolidated error report with error code classifications.

---

## 📊 Example Categories
- **ALLOCATION MANAGEMENT** → Limited Space Availability  
- **CARGO** → Cargo Details Missing, Weight Mismatch  
- **EQUIPMENT** → Depot Missing, Equipment Not Available  
- **INLAND** → MOT Mismatch, Start Address Missing  
- **ROUTING** → Vessel Omission, Vessel Service Restriction  

---

## 🛠️ Tech Stack
- **Python 3.x**
- **Libraries**:
  - `pandas`
  - `scikit-learn`
  - `matplotlib`
  - `seaborn`
  - `openpyxl`
  - `re`

---

## 📈 Model Evaluation
- **Accuracy Score**: Printed after training  
- **Classification Report**: Precision, Recall, F1-score  
- **Confusion Matrix**: Visualized with Seaborn heatmap  

---

## ⚙️ How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/asia-error-classification.git
   cd asia-error-classification
