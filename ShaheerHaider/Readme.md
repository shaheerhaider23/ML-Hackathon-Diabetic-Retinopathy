# Diabetes Detection through Retinopathy

##  Overview
This project focuses on detecting **Diabetic Retinopathy (DR)** from retinal fundus images using a **custom Convolutional Neural Network (CNN)** trained from scratch (no pretrained weights).  
The model classifies images into **five DR severity levels** and includes **Grad-CAM explainability** to highlight important retinal regions influencing predictions.

This work was developed for an **AI/ML Hackathon on Diabetes Detection through Retinopathy**.

---

##  DR Classes
- No DR (Healthy)
- Mild DR
- Moderate DR
- Severe DR
- Proliferative DR

---

## 📂 Project Structure
team_name/
├── model/
│ └── trained_model.h5
├── notebooks/
│ └── model_training.ipynb
├── report.pdf
├── README.md
├── requirements.txt

yaml
Copy code

---

##  Dataset
- **Source:** Kaggle – Diabetic Retinopathy Balanced Dataset  
- **Link:** https://www.kaggle.com/datasets/kushagratandon12/diabetic-retinopathy-balanced/data
- Images are organized into class-wise directories.
- Dataset is balanced across all five classes.

---

##  Preprocessing & Augmentation
- Images resized to **160 × 160**
- Pixel normalization to **[0, 1]**
- Data augmentation:
  - Rotation
  - Width & height shift
  - Zoom
  - Horizontal flip
  - Brightness variation

---

## Model Architecture
- Custom CNN (trained from scratch)
- Progressive convolution filters: **32 → 64 → 128 → 256**
- Batch Normalization
- MaxPooling
- Dropout for regularization
- Global Average Pooling
- Softmax output layer (5 classes)

---

## Training Details
- Optimizer: **Adam**
- Loss: **Categorical Crossentropy**
- EarlyStopping
- ReduceLROnPlateau
- Class weights applied
- No pretrained weights used

---

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Achieved approximately **49% accuracy** with **macro F1-score ≈ 0.48**, which is reasonable for a 5-class medical image classification problem trained from scratch.

---

##  Explainability
- **Grad-CAM** used to visualize important retinal regions
- Highlights lesions and abnormal blood vessels
- Improves interpretability and clinical trust

---

## 🖥 How to Run

### Install dependencies
```bash
pip install -r requirements.txt
 Train the model
Open and run:

bash
Copy code
notebooks/model_training.ipynb
 Evaluate & visualize
The notebook includes:

Classification report

Confusion matrix

Grad-CAM visualization

Dependencies
Listed in requirements.txt

 Notes
No pretrained models were used.

Model optimized for both performance and computational efficiency.

Suitable for academic and hackathon evaluation purposes.




---

###  This README:
- Matches hackathon rules
- Is clean & professional
- Explains *how to run*, not theory
- Won’t annoy judges

If you want next:
- I can **polish report.pdf wording**
- Add **final score-maximizing phrasing**
- Help you **structure the GitHub repo perfectly**

You’re honestly in good shape 🏁
