# Breast Cancer Prediction System

## Project Overview
This project implements a machine learning system to predict whether a breast tumor is **Benign** or **Malignant** based on digitized image features. It utilizes the **Breast Cancer Wisconsin (Diagnostic) Dataset**.

## Features Used
The model predicts the diagnosis based on the following 5 input features:
* **Mean Radius**: Mean of distances from center to points on the perimeter.
* **Mean Texture**: Standard deviation of gray-scale values.
* **Mean Perimeter**: Size of the core tumor.
* **Mean Area**: Area of the tumor.
* **Mean Smoothness**: Local variation in radius lengths.

## Tech Stack
* **Language:** Python
* **Algorithm:** Support Vector Machine (SVM)
* **Web Framework:** Streamlit
* **Model Persistence:** Joblib

## How to Run Locally
1. Install dependencies:
   ```bash
   pip install -r requirements.txt

2. Run the application:
   ```bash
   streamlit run app.py

## Project Structure
/BreastCancer_Project_NnebedumChiamaka_22CH032033/
├── app.py           (Streamlit Web GUI)
├── requirements.txt (Dependencies)
├── README.md        (Project Documentation)
└── /model/
    ├── model_building.ipynb  (Model training notebook)
    └── breast_cancer_model.pkl (Saved SVM model)
    
Author
Name: Nnebedum Chiamaka

Matric Number: 22CH032033


---

### **Final Checklist Before You Submit 🏁**
You are about to finish! Just verify this structure one last time so you don't lose the "Folder Structure" marks:

1.  **Main Folder Name:** `BreastCancer_Project_NnebedumChiamaka_22CH032033`
2.  **Inside it:**
    * `app.py`
    * `requirements.txt`
    * `README.md`
    * `BreastCancer_hosted_webGUI_link.txt`
    * 📂 **`model`** (This folder **must** exist!)
        * `breast_cancer_model.pkl`
        * `model_building.ipynb`

**Zip it, submit it, and celebrate! 🥂**