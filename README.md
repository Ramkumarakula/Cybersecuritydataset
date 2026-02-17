1. Understand the Data
Dataset overview
Worked with a cleaned cybersecurity events dataset (cybersecurity_attacks_cleaned.csv) containing 40k records.
Key fields: IP addresses, ports, protocol, packet metrics (Packet Length, Packet Type, Traffic Type), Anomaly Scores, Alerts/Warnings, Attack Type, Severity Level, Network Segment, Hour, etc.
Normal vs malicious indicators
Columns like Anomaly Scores, Malware Indicators, Alerts/Warnings, and Severity Level were identified as important signals for detecting suspicious activity.
2. Prepare & Clean the Data
Preprocessing (team work)
Missing values were handled, timestamps parsed, and noisy text fields cleaned by the team (resulting in the cleaned CSV).
Feature selection for ML (my part)
To avoid RAM issues and focus on meaningful variables, selected a subset of features for modeling:
Source Port, Destination Port, Protocol, Packet Length, Packet Type, Traffic Type, Malware Indicators, Anomaly Scores, Alerts/Warnings, Action Taken, Severity Level, Network Segment, Hour.
Encoding
Attack Type (target) and categorical features were encoded into numeric form using LabelEncoder, producing X (features) and y (labels) suitable for ML.
3. Perform EDA
Attack type distribution
The three attack classes (0, 1, 2) are roughly balanced, each with ~2.6–2.7k samples in the test set, meaning no strong class imbalance.
Basic patterns (supported by team’s EDA)
Certain ports, protocols, and network segments appear frequently across attacks.
Higher Anomaly Scores tend to be associated with more severe events, supporting their use as an important risk indicator.
4. Apply ML / Detection
Task definition
Built a multi-class classifier to predict Attack Type (3 classes) from the selected network and log features.
Model
Used a Random Forest classifier with a train–test split (80% train, 20% test, stratified by class).
Performance
Overall test accuracy ≈ 33%.
Precision/recall/F1 for each class around 0.31–0.35, as shown in the classification report.
The confusion matrix shows substantial confusion between the three attack types (many off‑diagonal values), meaning the model often mislabels one attack type as another.
Feature importance
Top contributing features for predicting Attack Type were:
Source Port, Destination Port, Anomaly Scores, Packet Length, Hour, followed by Protocol, Severity Level, Action Taken, Traffic Type, and Network Segment.
This indicates that traffic characteristics (ports, size, time of day) and anomaly scores are key drivers for the model’s decisions.
5. Generate Insights & Recommendations
Insights from results
The model’s accuracy (~33%) is only slightly better than random guessing among 3 balanced classes, indicating that attack types are hard to distinguish using the current feature set.
The confusion matrix confirms that all three attack types share similar patterns, leading to frequent misclassifications.
Despite limited accuracy, feature importance highlights which aspects of the traffic are most informative: ports, anomaly scores, packet size, and time (hour).
Security recommendations
Use this model as a baseline / decision-support tool, not as a standalone detector, since it cannot reliably separate detailed attack types.
Prioritize monitoring and alerting on combinations of:
High Anomaly Scores,
High‑risk Source/Destination Port ranges,
Specific Network Segments and Protocols,
especially during risky Hour ranges where attacks are frequent.
For future work, consider:
Engineering richer features from Payload Data, Firewall Logs, and IDS/IPS Alerts.
Simplifying the prediction task to high vs low severity or attack vs non‑attack, which may yield stronger models and more actionable outputs for SOC teams.
