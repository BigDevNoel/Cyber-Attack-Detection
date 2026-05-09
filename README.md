# Cyber Attack Detection

## What it is
A deep learning project focused on network security, specifically designed to classify and detect various types of cyber attacks (e.g., DDoS, Malware, Man-in-the-Middle) based on network traffic logs.

## Architecture
The project utilizes a multi-input Neural Network (`CyberModel`) implemented in PyTorch:
- **Categorical Processing**: `nn.Embedding` layers handle categorical features like protocol, device type, and network zone.
- **Numerical Processing**: Standardized numerical features are concatenated with the embeddings.
- **Hidden Layers**: Dense layers with `BatchNorm1d`, `ReLU` activations, and `Dropout` (0.3) for regularization.
- **Output**: A final linear layer projects to the number of attack classes.

## Dataset
The model uses a network traffic dataset for classification.
- **File**: `cyber_attack_10k_balanced_shuffled.csv`.
- **Location**: This file should be placed in a `datasets/` folder sibling to the project directory (at `../datasets/`).
- **Loading**: Data is loaded using `pandas.read_csv()` and preprocessed using Scikit-learn's `LabelEncoder` and `StandardScaler`.
- **Features**: Includes `protocol`, `device_type`, `port_category`, `network_zone`, `packet_size_mean`, `duration_seconds`, and `anomaly_score`.
- **Target**: `attack_type`.

## Training
- **Framework**: PyTorch & Scikit-learn.
- **Preprocessing**: Label encoding for categories and `StandardScaler` for numerical values.
- **Optimizer**: Adam (learning rate: 1e-3).
- **Loss**: Cross-Entropy Loss for multi-class classification.
- **Split**: 80/20 Train-Test split with stratification.

## Results
The model tracks training and testing accuracy across epochs, providing a robust baseline for identifying malicious network patterns with high precision.
