**Supervised DAE-X: Joint-Loss Explainable Autoencoder-GRU Framework for IIoT Intrusion Detection**
This repository contains the implementation and experimental notebooks for the paper: "Supervised DAE-X: Joint-Loss Explainable Autoencoder-GRU Framework for IIoT Intrusion Detection" Submitted to: IEEE Access

**1. Project Overview**
This project presents a supervised hybrid deep learning framework for intrusion detection in Industrial Internet of Things (IIoT) environments. It addresses the fundamental limitations of traditional unsupervised autoencoders—which rely on brittle reconstruction error (RE) thresholds—by redefining autoencoders as discriminative feature extractors optimized via a joint loss function.

The framework integrates:

Supervised Deep Autoencoders (DNN, LSTM, RNN)
Gated Recurrent Unit (GRU) as a non-linear gated latent-feature aggregator
Joint Loss Optimization (Cross-Entropy + Mean Squared Error)
Explainability via SHAP and LIME

**2. Repository Structure**
The repository currently contains the following notebooks:

IDS_IIoT_Dataset.ipynb
DNN+GRU_AutoEncoder.ipynb
LSTM_RNN+GRU_AutoEncoder.ipynb
AblationStudy.ipynb

**Description:**

**IDS_IIoT_Dataset.ipynb** Data loading, exploration, and rigorous preprocessing pipeline (Train-Test split, Label Encoding, One-Hot Encoding, Standard Scaling) strictly applied to prevent data leakage.

**DNN+GRU_AutoEncoder.ipynb** Implementation of the DNN-Autoencoder + GRU classifier trained with the joint loss function. Includes training, evaluation, and XAI interpretation (SHAP/LIME).

**LSTM_RNN+GRU_AutoEncoder.ipynb** Implementation of the LSTM-Autoencoder + GRU and RNN-Autoencoder + GRU hybrid architectures, including training, evaluation, and result visualizations.

**AblationStudy.ipynb** Rigorous ablation experiments evaluating loss function ablation, latent dimension sensitivity, β sensitivity, depth sensitivity, GRU size sensitivity, and dropout sensitivity.

**3. Dataset Availability**
The framework is evaluated on the Edge-IIoTset Cyber Security Dataset.

Kaggle Link: https://www.kaggle.com/datasets/moruii/edge-iiotset-cyber-security-dataset

Note: Due to the large size of the dataset, it is not included in this repository. Please download it from the official Kaggle link and place the CSV file in the working directory before running the notebooks.

**4. Implemented Models**

**4.1 DNN Autoencoder + GRU**
Utilizes dense layers for efficient non-linear feature compression. The DNN-GRU variant achieves the highest detection accuracy (97.0%) with an optimal trade-off between representation learning and classification.

**4.2 LSTM Autoencoder + GRU**
Captures long-term temporal dependencies in network traffic before passing compressed features to the GRU classifier.

**4.3 RNN Autoencoder + GRU**
Learns sequential feature representations using SimpleRNN units for temporal traffic analysis.

**5. Requirements**
Python >= 3.8
TensorFlow
NumPy
Pandas
Scikit-learn
SHAP
LIME
Matplotlib
Seaborn
Jupyter Notebook
Install dependencies using:

pip install -r requirements.txt

**6. Experimental Pipeline**
Preprocess Edge-IIoT dataset (Split -> Scale -> Encode)
Train supervised autoencoders with joint loss optimization
Extract discriminative latent representations
Classify intrusion categories via the GRU aggregator
Evaluate detection performance (Accuracy, F1-score, ROC-AUC)
Conduct comprehensive ablation studies
Interpret global and local predictions using SHAP and LIME

**7. Evaluation Metrics**
Accuracy
Precision
Recall
F1-score (Macro & Weighted)
ROC-AUC
Confusion Matrix
Inference Time (ms/sample)

**8. License**
This repository is provided for academic and research purposes.

**9. Citation**
Available soon (Submitted to IEEE Access)
