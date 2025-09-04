# Homogeneous-Solution-Classifier-ML-PINN-for-Polymer-Solvent-Miscibility.

This project applies **Machine Learning (ML)** and **Physics-Informed Neural Networks (PINNs)** to classify the **miscibility of polymer–solvent solutions**.  
We use the **Binary Polymer Solution Cloud Point Database (PPPDB)** and extract molecular descriptors from SMILES with **RDKit**.  

---

## 🚀 Project Highlights
- **Dataset**: Binary Polymer Solution Cloud Point Database (PPPDB)  
- **Feature Engineering**: Extracted polymer & solvent descriptors (MolWt, LogP, TPSA, H-bond donors/acceptors, rotatable bonds) using RDKit.  
- **Models Compared**:  
  - Random Forest Classifier (baseline)  
  - Artificial Neural Network (ANN)  
  - Physics-Informed Neural Network (PINN with surrogate physics loss)  
- **Physics-Informed Approach**: Since no direct governing equation for miscibility was available, we introduced a **surrogate physics loss** based on a regression model of key polymer properties (Mw, PDI, φ, w, pressure).  
- **Performance Metrics**: Accuracy, Precision, Recall, F1 Score  

---
## 📂 Dataset
**Source**: [PPPDB – Binary Polymer Solution Cloud Point Database](https://pppdb.uchicago.edu/cloud_points)  
Each record contains:  
- Polymer (CAS, SMILES, Mw, PDI)  
- Solvent (CAS, SMILES)  
- Cloud Point Temperature (°C)  
- Pressure (MPa), Polymer fraction (φ, w)  
- Target: **1-Phase (positive/negative)** → miscibility region
---

## 🧪 Methodology
1. **Preprocessing**  
   - Removed missing values  
   - Converted target (`1-Phase`) to binary labels  
   - Standardized features  

2. **Feature Engineering with RDKit**  
   - Molecular weight, LogP, TPSA  
   - H-bond donors/acceptors  
   - Rotatable bonds  

3. **Models**  
   - **Random Forest** → baseline classification, feature importance analysis  
   - **ANN (Data-driven)** → fully connected neural network (PyTorch, ReLU activations)  
   - **PINN (Surrogate Physics-Informed Loss)**  
     - Since no explicit governing equation for miscibility was available,  
       a **linear regression surrogate model** was derived using polymer properties (Mw, PDI, φ, w, pressure).  
     - This surrogate model was integrated as an **additional physics loss term**,  
       guiding the ANN towards **physically consistent predictions**.  


## 🛠️ Tech Stack
- **Python**, **PyTorch**, **scikit-learn**  
- **RDKit** (molecular descriptors)  
- **Pandas**, **NumPy**, **Matplotlib**  

---

## 📌 How to Run
Clone this repo:
   ```bash
   git clone https://github.com/yourusername/Polymer-Solution-Classifier.git
   cd Polymer-Solution-Classifier
   ```



## 📖 References
- PPPDB: Polymer Property Predictor and Database  
- RDKit: Open-source cheminformatics toolkit  
- Physics-Informed Neural Networks (PINNs) in scientific ML  

---

## ✨ Author
**Thasin Chowdhury Upoma**  


