PROJECT REPORT

Objective:

The primary goal of this project was to develop and implement a machine learning-based Network Anomaly Detection System, with the ability to identify malicious behavior vs normal behavior in network traffic. The system is intended to simulate a kind of light-weight version of an intrusion detection system (IDS), and provide threat classification. Our final solution is integrated with an API for use in security environments.

Background:

Modern cybersecurity threats continue to grow in complexity and frequency, and thus, organizations need scalable, intelligent intrusion detection systems that can detect anomalous activity in real time. Initially, we considered using a Raspberry Pi honeypot to observe attack behavior, but limitations in processing power, detectability, and security risks made us pivot toward a machine learning-driven approach instead. This allowed for more flexibility, better performance, and deeper insights and understanding into how modern IDS systems work.

Methodology:

Data Collection: We selected and preprocessed three public, high-quality datasets commonly used in intrusion detection research: UNSW-NB15, UNSW 2018 IoT Botnet, and CIC-IDS 2017.
Preprocessing: We standardized the datasets by aligning column names and structures, removed irrelevant or duplicate fields, and handled missing values using SimpleImputer.
Feature Encoding & Scaling: Categorical features were label-encoded and numeric data was scaled using StandardScaler.
Feature Selection: Top features were selected based on Gini Importance (Random Forest) and Permutation Importance.
Model Development: We trained two models: Random Forest and Logistic Regression. Random Forest initially showed perfect accuracy but was overfitting. Logistic Regression provided more realistic performance and interpretability.
Evaluation: We used classification metrics (precision, recall, F1-score), ROC curves, and AUC scores to evaluate model performance.
Integration: We deployed the final Logistic Regression model through a FastAPI web service, enabling JSON input and real-time predictions.

Key Findings:

Logistic Regression achieved an accuracy of 96%, with a ROC AUC score of 0.998.
The model demonstrated high precision and recall for identifying attack traffic.
SMOTE successfully balanced the dataset, resolving the issue of class imbalance.
The FastAPI deployment proved effective for integrating machine learning models into real-time systems.

Conclusion:

In this project, we built a complete network anomaly detection system, from raw data to real-time API deployment. We combined, cleaned, and standardized three complex datasets, engineered features, balanced and scaled the data, and trained multiple models to detect malicious network traffic. We tested both Random Forest and Logistic Regression, ultimately favoring logistic regression for its transparency and generalizability. We also developed a FastAPI-based interface to allow live predictions, making the model deployable in a real-world scenario.

Project Milestones:

Milestone 1: Data Collection and Preprocessing — Download, clean, and standardize multiple datasets.
Milestone 2: Feature Engineering and Balancing — Encode, scale, and apply SMOTE for class balance.
Milestone 3: Model Development — Train and evaluate Random Forest and Logistic Regression models.
Milestone 4: API Integration — Build and deploy a FastAPI interface.
Milestone 5: Model Evaluation and Visualization — Create confusion matrix, ROC curve, and final performance metrics.

Materials List:

1. Jupyter Notebook
2. VS Code / FastAPI Environment
3. Public Datasets: CIC-IDS 2017, UNSW-NB15, UNSW 2018 IoT
4. Python Libraries: scikit-learn, imbalanced-learn, pandas, seaborn, matplotlib, uvicorn

Deliverables:

1. Final project report
2. PowerPoint presentation
3. Trained ML models and preprocessors (.pkl files)
4. Confusion Matrix and ROC curve visualizations 
5. Deployed FastAPI application with testable endpoint
6. GitHub repository with all source code: https://github.com/zzjay-005/S25_CSS_04_ZS

Professional Accomplishments:

- Learned and applied preprocessing techniques for cybersecurity datasets
- Learned foundational knowledge for Machine Learning, and developing different types of models.
- Developed and deployed a FastAPI-based machine learning API
- Gained experience with real-world datasets and handling data imbalance.

Milestone 1:  Data Collection and Preprocessing

For our first milestone, we focused on collecting high-quality datasets and preprocessing the raw data to prepare it for training.
We selected three widely recognized datasets used in network intrusion detection research:

UNSW 2018 IoT Botnet Dataset — this contained both benign traffic and various botnet attacks.
UNSW-NB15 — a diverse dataset with attacks like Fuzzers, DoS, Exploits, Backdoors, Worms, and more.
CIC-IDS 2017 — which featured real-world traffic including DDoS, Botnet, and brute-force attacks.


In addition to this, we had to standardize column labels and structure, combine datasets, drop irrelevant or duplicate columns and handle any potential missing values. And then finally, we had to convert categorical columns into numerical format using label encoding.

Milestone 2:  Feature Engineering and Selection

After completing the initial preprocessing and cleaning, we moved on to Milestone 2, where the focus was on preparing the data for training.
The first step in this stage was to define our target variable, which was the label column, indicating whether a record was benign or an attack. All other columns became our features for model training.

We then split the dataset into training and testing sets using an 80/20 ratio.This gave us a training set for the model to learn from, and a separate testing set to evaluate how well the model would generalize to new data.

After splitting, we noticed that the dataset was very imbalanced, meaning there were much more normal, benign network records than there were attack records, with 643,000 benign and 21,000 attack records.

To combat this, we applied something called SMOTE. It is short for Synthetic Minority Oversampling Technique. It works by generating synthetic samples based on the dataset, allowing the model to learn from a more balanced dataset without simply duplicating records.

Once the data was balanced, we applied feature scaling using StandardScaler. This was important because many machine learning algorithms perform better when all features are on the same scale.


Milestone 3:  Model Development and Training

For Milestone 3, we moved into the model training phase. I trained the model using our scaled and SMOTE-balanced training data, and then evaluated it to estimate how well it generalizes.
The model consistently achieved near-perfect scores, which at first seemed like a good sign but I quickly realized that this might be too good to be true, since Random Forest could easily just memorize identifiers which could be leading to overfitting.

To address this, I trained a second model using Logistic Regression, which is a linear classifier. Unlike Random Forests, logistic regression is more constrained and it assumes a linear relationship between input features. This can make it less prone to overfitting and forces the model to rely on general patterns in the data. While the logistic regression model didn't achieve perfect accuracy, it provided more realistic performance.
We also evaluated the logistic regression model using unseen test data with good results.

Milestone 4:  Deployment and Integration

For our milestone 4, we developed an API using FastAPI to make our model usable outside of JupyterNotebook. The API accepts JSON input containing new traffic data, and performs the same preprocessing steps used during training: encoding, imputing missing values, scaling, and then predicting using the logistic regression model.

A key part of preparing the API was deciding which features to accept. Since our model was trained on a specific set of features in a specific order, we needed to match that exactly, or the model would break.

Milestone 5:  Evaluation and Optimization

After getting the API set up, I tested it using random data that would suggest either normal or malicious activity. The API was able to take in the new input, preprocess it the same way as the training data, and return predictions. This helped confirm that the model could still perform on data it hadn’t seen before, and that the API actually worked the way it was supposed to. It also showed that the system could realistically be used in a real-world setup or connected to something bigger, like a larger security system.
Example Inputs:

References <br>
Built In. (n.d.). Train test split: What it means and how to use it. https://builtin.com/data-science/train-test-split#:~:text=Train%20test%20split%20is%20a,model%20performs%20on%20new%20data <br>
Concept: Classification algorithms. Dataiku Knowledge Base. (n.d.). https://knowledge.dataiku.com/latest/ml-analytics/ml-concepts/concept-classification.html <br>
FastAPI. (n.d.). FastAPI documentation. https://fastapi.tiangolo.com/ <br>
GeeksforGeeks. (2021, September 16). Deploying ML models as API using FastAPI. https://www.geeksforgeeks.org/deploying-ml-models-as-api-using-fastapi/ <br>
GeeksforGeeks. (2021, September 28). ML: Handle missing data with Simple Imputer. https://www.geeksforgeeks.org/ml-handle-missing-data-with-simple-imputer/ <br>
GeeksforGeeks. (2024, August 14). ML: Handling imbalanced data with SMOTE and Near Miss algorithm in Python. https://www.geeksforgeeks.org/ml-handling-imbalanced-data-with-smote-and-near-miss-algorithm-in-python/ <br>
GeeksforGeeks. (2025, April 28). Logistic regression vs random forest classifier. https://www.geeksforgeeks.org/logistic-regression-vs-random-forest-classifier/ <br>
GeeksforGeeks. (2025b, February 12). Label encoding in Python. https://www.geeksforgeeks.org/ml-label-encoding-of-datasets-in-python/ <br>
Google. (n.d.). Classification: ROC and AUC | Machine learning | Google for developers. https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc <br>
Moustafa, N., & Slay, J. (2015). UNSW-NB15: A comprehensive data set for network intrusion detection systems (UNSW-NB15 network data set). In Military Communications and Information Systems Conference (MilCIS). IEEE. https://research.unsw.edu.au/projects/unsw-nb15-dataset <br>
Moustafa, N., & Turnbull, B. (2019). An updated botnet dataset for machine learning applications. In 2019 International Conference on Machine Learning and Data Engineering (iCMLDE). IEEE. <br>
scikit-learn. (n.d.). Permutation importance vs random forest feature importance (MDI). https://scikit-learn.org/stable/auto_examples/inspection/plot_permutation_importance.html <br>
scikit-learn. (n.d.-a). Importance of feature scaling. https://scikit-learn.org/stable/auto_examples/preprocessing/plot_scaling_importance.html <br>
Sharafaldin, I., Lashkari, A. H., & Ghorbani, A. A. (2018). Toward generating a new intrusion detection dataset and intrusion traffic characterization. In Proceedings of the 4th International Conference on Information Systems Security and Privacy (ICISSP). SCITEPRESS. https://www.unb.ca/cic/datasets/ids-2017.html