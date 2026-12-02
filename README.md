# Project 1 - SMS Spam Detection

Classifies SMS messages as **spam** or **ham** using TF-IDF features and four classifiers (Multinomial Naive Bayes, Logistic Regression, Linear SVM, Random Forest).

* **Dataset:** SMS Spam Collection (5,572 messages), downloaded automatically in the notebook.
* **Steps:** load -> EDA -> clean text -> TF-IDF -> train/compare models -> confusion matrix and classification report -> top spam words -> predict new messages -> save model.
* **Metrics:** accuracy, precision, recall, F1 (spam is the minority class, so F1 is used to pick the best model).
* **Run:** open `Spam_Detection.ipynb` in Colab -> Runtime -> Run all.
