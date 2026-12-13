# Network Traffic Anomaly Detection

## Project Overview
This is an educational machine learning project focused on detecting DDoS attacks in network traffic using the CIC-IDS2017 dataset.

## Dataset
- Dataset: CIC-IDS2017
- File: Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv
- Total records before cleaning: 225,745
- Features: 78
- Classes: BENIGN and DDoS

## Data Preprocessing
- Handling missing and infinite values
- Removing duplicate records
- Splitting data into training and testing sets
- Applying median imputation

## Machine Learning Model
- Algorithm: Random Forest Classifier
- Number of estimators: 100
- Random state: 42

## Evaluation
The model was evaluated using:
- Accuracy
- Confusion Matrix
- Classification Report
- Feature Importance

An additional evaluation was performed using an ordered-row split.

**Note:** The ordered-row split is not a true time-based evaluation because the dataset does not contain a timestamp column.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook
- Git and GitHub

## Project Status
Educational project – In Progress.
