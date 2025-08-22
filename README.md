📑 Full Project Summary: Problem Topic Classification using NLP & ML

This project focuses on classifying problem statements into predefined topics using Natural Language Processing (NLP) and Machine Learning (ML) techniques. Below is the step-by-step pipeline of the script:

🔹 1. Data Loading & Exploration

Imported the dataset browse_comp_data_set.csv using Pandas.

Checked shape, info, missing values, and duplicates to understand dataset quality.

Explored descriptive statistics to get an overview of text lengths and topics.

🔹 2. Exploratory Data Analysis (EDA)

Distribution of Topics: Visualized the count of different problem_topic categories using Seaborn.

Problem Length Analysis:

Histogram of character lengths of problem statements.

Boxenplot showing variation of text lengths across problem topics.

Word Frequency Analysis:

Extracted the top 25 most frequent tokens using CountVectorizer.

Displayed them in a bar chart to reveal common keywords.

🔹 3. Feature Engineering

Converted raw text into numerical features using:

CountVectorizer (word frequency-based representation).

TF-IDF Vectorizer (term importance scaling).

🔹 4. Model Building & Training

Two ML models were developed to classify the problem topics:

Pipeline 1 – Naive Bayes Classifier

CountVectorizer + MultinomialNB.

Trained on X_train, evaluated on X_test.

Pipeline 2 – Logistic Regression Classifier

TF-IDF Vectorizer + Logistic Regression.

Balanced class weights and increased iterations for better convergence.

🔹 5. Model Evaluation

Accuracy Scores: Reported model performance in percentage terms.

Classification Reports: Precision, recall, and F1-scores for each problem topic.

Confusion Matrix Heatmaps: Visual comparison of predicted vs. actual labels for both models.

🔹 6. Results & Insights

Naive Bayes: Fast and efficient baseline model for topic classification.

Logistic Regression: Achieved better accuracy and balanced performance across multiple categories.

Key Insight: Logistic Regression with TF-IDF captured topic-specific word importance more effectively than Naive Bayes.

🔹 7. Applications

This project can be applied in:

📞 Customer Support: Auto-tagging queries by category.

🎓 Education Platforms: Sorting questions into subjects/topics.

🖥 Helpdesk Automation: Prioritizing tickets based on issue type.

✅ Final Note

This project demonstrates a complete NLP + ML pipeline: from EDA → text preprocessing → feature extraction → model training → evaluation → visualization.
It highlights the practical use of machine learning for text classification with real-world applicability.

👉 In short:
It’s an NLP text classification project using Naive Bayes and Logistic Regression with strong emphasis on EDA, word frequency analysis, feature engineering, and performance evaluation.
