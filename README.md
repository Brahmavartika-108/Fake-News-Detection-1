# 📰 Multi-Modal Fake News Detection Framework

An integrated web mining framework for automated fake news detection using **textual, structural, and behavioral features**.  
The system combines TF-IDF, PageRank-based authority modeling, and engagement indicators within a Logistic Regression classifier to achieve high accuracy and strong generalization.

---

## 📌 Project Overview

The rapid spread of misinformation across digital platforms necessitates scalable and intelligent detection systems. This project proposes a **multi-modal feature fusion approach** that integrates:

- 📄 Textual semantics (TF-IDF)
- 🌐 Structural authority (PageRank-based modeling)
- 📊 Behavioral engagement indicators
- 🤖 Logistic Regression classification

Unlike deep learning-heavy models, this framework is:
- Computationally efficient
- Interpretable
- Scalable for real-time deployment

---

## 📊 Performance Metrics

| Metric | Value |
|--------|-------|
| Training Accuracy | 99.03% |
| Testing Accuracy | 98.70% |
| Cross-Validation Accuracy | 97.45% |
| Precision | 0.99 |
| Recall | 0.99 |
| F1-Score | 0.99 |
| ROC-AUC | ≈ 0.99 |

✔ Minimal overfitting  
✔ Strong generalization  
✔ Balanced classification  

---

## 🏗 Architecture Overview

1. Data Preprocessing  
2. TF-IDF Feature Extraction  
3. Structural Authority Modeling (PageRank)  
4. Behavioral Feature Integration  
5. Feature Fusion  
6. Logistic Regression Classification  

---

## 📁 Dataset

- **ISOT Fake News Dataset**
  - True.csv
  - Fake.csv
- Source: Kaggle

---

## 🛠 Technologies Used

- Python
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- NetworkX

---

## 📈 Visualizations

- Confusion Matrix
- ROC Curve
- Feature Fusion Architecture Diagram

---

## 🔬 Research Contribution

This project demonstrates that combining heterogeneous web signals significantly improves robustness compared to single-modality approaches. The framework provides a scalable and interpretable alternative to deep neural architectures for misinformation detection.

---

## 🎓 Academic Details

**Name:** Utsa Das  
**Roll No.:** 10200123058  
**Registration No.:** 231020110058  
**Stream:** B.Tech, 3rd Year  
**Semester:** 6th  
**Department:** Computer Science and Engineering  

**Under the Guidance of:**  
Dr. Kousik Dasgupta  

---

## 🚀 Future Work

- Transformer-based semantic modeling
- Dynamic graph embeddings
- Real-time social media integration
- Deployment using REST APIs

---

## 📜 License

This project is developed for academic and research purposes.
