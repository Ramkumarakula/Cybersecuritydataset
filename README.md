Project Overview
Goal
Analyze a synthetic cybersecurity log dataset and build a basic detection model to classify network events by Attack Type.
Dataset
Raw: cybersecurity_attacks.csv → cleaned: cybersecurity_attacks_cleaned.csv.
~40,000 rows with fields such as timestamps, IP addresses, ports, protocol, packet metrics, anomaly scores, alerts, attack labels, severity level, and context (segment, hour, etc.).
1. Understanding the Data
Column review
Identified key groups of features:
Network info: Source IP Address, Destination IP Address, Source Port, Destination Port, Protocol.
Packet metrics: Packet Length, Packet Type, Traffic Type.
Risk indicators: Malware Indicators, Anomaly Scores, Alerts/Warnings, Severity Level, Action Taken.
Context: Network Segment, Geo-location Data, Hour, user/device information.
Target selection
Chose Attack Type as the prediction target for the ML/detection component.
Interpreted Attack Type as a multi‑class label (3 attack categories).
2. Data Preparation & Cleaning
Team preprocessing
Handled missing values, standardized formats (e.g., timestamps), and removed noisy or irrelevant fields to produce cybersecurity_attacks_cleaned.csv.
Feature selection for modeling (ML part)
To keep the model efficient and interpretable, selected a focused subset of features:
Source Port, Destination Port, Protocol, Packet Length, Packet Type, Traffic Type,
Malware Indicators, Anomaly Scores, Alerts/Warnings, Action Taken,
Severity Level, Network Segment, Hour.
Encoding
Dropped rows with missing Attack Type.
Encoded Attack Type (target) into numeric labels using LabelEncoder.
Encoded categorical feature columns using LabelEncoder so that all features in X are numeric and suitable for ML.
3. Exploratory Data Analysis (EDA)
Attack type distribution
Verified that the three attack classes (0, 1, 2) are roughly balanced, each with around 2.6–2.7k samples in the test set.
No severe class imbalance, so accuracy and macro metrics are meaningful.
High‑level observations
Certain combinations of Source/Destination Port, Protocol, and Network Segment appear more frequently across attack records.
Higher Anomaly Scores are generally associated with more severe events, indicating that anomaly scores are a strong risk signal.
Time features (Hour) show that attack events are distributed across the day, with some hours more active than others.
4. ML / Detection Modeling
Model objective
Predict the Attack Type for each event using selected network, risk, and context features.
Train/test split
Performed an 80/20 split of the cleaned data, stratified by Attack Type so that the class proportions are preserved in both train and test sets.
Model choice
Used a Random Forest classifier with a limited depth and number of trees to balance performance and resource usage.
Evaluation results
Overall accuracy: approximately 33% on the test set.
For each of the three attack classes, precision/recall/F1 are around 0.31–0.35.
The confusion matrix shows substantial off‑diagonal values, meaning the model frequently confuses one attack type with another and does not clearly separate the three classes.
Feature importance
Top features for predicting Attack Type include:
Source Port, Destination Port, Anomaly Scores, Packet Length, Hour,
followed by Protocol, Severity Level, Action Taken, Traffic Type, Network Segment.
This indicates that attack classification is most influenced by ports, anomaly scores, packet size, and time‑of‑day, along with some context about protocol and segment.
5. Insights & Security Recommendations
Insights from analysis and model
The model’s accuracy (~33%) is only slightly better than random guessing among 3 balanced classes, indicating that detailed attack‑type classification is difficult with the current feature set.
The confusion matrix confirms that all three attack types share similar patterns: many events of one class are misclassified as the others.
However, feature importance highlights which signals matter most: specific port ranges, high anomaly scores, larger packet lengths, and certain hours/segments.
Security recommendations
Treat the current model as a baseline decision‑support tool rather than a production‑grade detector. It can help prioritize which events may be interesting but should not replace rule‑based systems or analyst review.
Strengthen monitoring and alerting on flows with:
High Anomaly Scores,
High‑risk Source/Destination Port ranges,
Specific Network Segments and Protocols,
especially during time windows (Hour) where attacks are more common.
For future improvements, consider:
Engineering richer features from Payload Data, Firewall Logs, and IDS/IPS Alerts (e.g., signatures, derived indicators).
Simplifying the prediction task to high vs low severity or attack vs non‑attack, which may yield higher accuracy and more practical models for a SOC environment.
Challenges Faced & How We Solved Them
Handling large data in Google Colab (RAM issue)
Problem: Initial attempts using full one‑hot encoding on all categorical columns created more than 25,000 features, causing Colab to run out of memory and crash.
Solution: Restarted the runtime, reduced the feature set to a smaller, meaningful subset (ports, protocol, anomaly score, severity, etc.), and switched to LabelEncoder for categorical variables. This kept the feature matrix compact and allowed the model to train successfully.
Designing a realistic prediction task
Problem: Even with a trained Random Forest, accuracy stayed around 33%, which at first seemed too low.
Solution: Recognized that predicting exact attack type (3 similar classes) is inherently hard with limited high‑level features. Instead of forcing high accuracy, we used the classification report and confusion matrix to understand misclassifications and to argue that more detailed features are needed for fine‑grained attack classification. This reframed the model as a learning baseline and source of insights rather than a perfect classifier.
Understanding the ML workflow end‑to‑end
Problem: Connecting all steps (from loading data to interpreting metrics) was initially confusing.
Solution: Broke the work into clear stages:
Load cleaned data and choose Attack Type as target.
Select a focused set of relevant features.
Encode categorical variables and target into numeric form.
Split into train/test sets.
Train a Random Forest model.
Evaluate using classification report and confusion matrix.
Interpret feature importances and turn them into security insights.
This structured pipeline made the process easier to understand, debug, and explain in the final report.
