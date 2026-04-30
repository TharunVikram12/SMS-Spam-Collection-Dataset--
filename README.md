# SMS-Spam Collection Dataset

# 🔍 Overview
This project focuses on building an **AI-powered Email Spam Filtering and Prioritization System** that helps users efficiently manage their inbox.
The system not only classifies emails as **Spam** or **Not Spam (Ham)** but also assigns a **priority level (High / Medium / Low)** based on relevance and urgency.

# 🎯 Problem Statement
With the increasing volume of emails, users often face:
* Difficulty identifying important emails
* Time wasted sorting through spam
* Inefficient inbox management
Traditional spam filters fail to adapt to evolving spam patterns and do not prioritize emails effectively.

# 💡 Solution
This system uses **Machine Learning techniques** to:
* Detect spam emails accurately
* Prioritize emails based on importance
* Improve productivity and reduce clutter

# 📂 Dataset
* **Dataset Used:** SMS Spam Collection Dataset
* **Source:** Kaggle
* **Records:** ~5,500 messages
* **Labels:**
  * `spam` → Unwanted messages
  * `ham` → Legitimate messages

# ⚙️ Technologies Used
* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib / Seaborn

# 🔄 Workflow
# 1. Data Preprocessing
* Lowercasing text
* Removing punctuation and stopwords
* Tokenization
* TF-IDF Vectorization

# 2. Model Training
Three machine learning models were implemented:
* Naïve Bayes
* Logistic Regression
* Decision Tree

# 3. Cross Validation
* Applied **k-fold cross-validation** to ensure model reliability

# 4. Evaluation Metrics
* Precision
* Recall
* F1-score
* Confusion Matrix

# 🤖 Models Used
# 1. Naïve Bayes
* Best suited for text classification
* Fast and efficient
# 2. Logistic Regression
* Provides strong baseline performance
# 3. Decision Tree
* Easy to interpret model

# 📊 Results
* Successfully classified emails into Spam / Not Spam
* Compared performance of all three models
* Generated confusion matrix and classification report
* Identified important keywords influencing predictions

# 📈 Output
* Spam Classification Model
* Email Classification Predictions
* Priority Labels (High / Medium / Low)
* Confusion Matrix Visualization
* Precision, Recall, F1-score
* Important Features/Keywords



# 👨‍💻 Author
* TharunVikraman

# 📜 License
This project is for educational purposes.

# 📌 Conclusion
This project successfully classifies emails as spam or not spam using machine learning and assigns priority levels to improve inbox management. It helps reduce unwanted emails and ensures important messages are not missed, enhancing overall productivity.
