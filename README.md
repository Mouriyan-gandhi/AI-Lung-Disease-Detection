# AI Lung Disease Detection

This project demonstrates a deep learning solution to classify chest X-ray images into three categories: **Normal**, **Pneumonia**, and **Tuberculosis**. The goal is to assist doctors in making faster and more accurate diagnoses by leveraging computer vision and deep learning.

---

## 🔹 Features

- **Data Preprocessing:**  
  - Image resizing to standard dimensions  
  - Normalization for faster convergence  
  - Data augmentation to improve generalization  

- **Model Architecture:**  
  - Transfer learning using **ResNet50**  
  - Added **Dropout** and **Batch Normalization** layers to prevent overfitting  

- **Training:**  
  - Trained with early stopping to avoid overfitting  
  - Optimized using Adam optimizer  

- **Evaluation:**  
  - Metrics: **Accuracy**, **Precision**, **Recall**, **F1-Score**, **AUC-ROC**  
  - Confusion matrix and ROC plots for interpretability  

- **Ethical Considerations:**  
  - Discussion on potential data biases  
  - Considerations for fairness and safe deployment in healthcare  

---

## 📂 Repository Structure

AI_Lung_Disease_Detection/
│
├── README.md
├── Lung_Disease_Classification.ipynb ← Jupyter Notebook with full workflow
├── requirements.txt ← Python packages required
├── dataset/ ← Optional: sample or links to datasets
└── assets/ ← Optional: images, plots, visualizations

## 🚀 How to Run

1. **Clone the repository**
```bash
git clone https://github.com/your-username/AI_Lung_Disease_Detection.git
cd AI_Lung_Disease_Detection
Install required packages

pip install -r requirements.txt
Open the notebook

Run Lung_Disease_Classification.ipynb in Jupyter Notebook or Google Colab.

Dataset

You can use any public chest X-ray dataset (Kaggle, GitHub, etc.)
Recommended dataset split: 70% train, 15% validation, 15% test

📊 Sample Results (From Notebook)
Class	     Precision	Recall	F1-Score	Support
NORMAL	      0.85	   0.96	   0.90	    839
PNEUMONIA	    0.93	   0.90	   0.92	    640
TUBERCULOSIS	0.99	   0.80	   0.89	    480
Overall	—	—	0.90	1959

Test Accuracy: 90.15%

Confusion matrix and ROC plots included in the notebook for deeper analysis

⚖️ Ethical Considerations
Potential bias in the dataset could affect minority groups or rare conditions

Recommendations to ensure fairness:

Use diverse datasets from multiple sources

Validate the model on unseen real-world data

Explainability is crucial in healthcare; visualizations and evaluation metrics help build trust

📌 References
Kaggle Datasets: Chest X-Ray Images

TensorFlow & Keras Documentation: https://www.tensorflow.org

ResNet50 Architecture: He et al., 2015

👨‍💻 Author
Your Name – Mouriyan Gandhi
Email: gandhimouriyan1234@gmail.com
