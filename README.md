# Customer-Churn-Prediction 
## 1. Business Problem
Customer churn is a critical challenge for subscription-based businesses and financial institutions. Every churned customer reduces lifetime value (LTV) and increases acquisition costs.
The goal of this project is to:
 - Identify which customers are most likely to churn.
 - Understand why they churn using feature insights.
 - Provide product managers with actionable strategies to improve retention.
   
## 2. Dataset
 - **Source**: Churn_Modelling dataset (10,000+ customers, banking domain).
 - **Target variable**: Exited → 1 if customer churned, 0 otherwise.
 - **Features include**: demographics (age, gender, geography), account balance, credit score, tenure, number of products, and activity metrics.
   
## 3. Exploratory Data Analysis (EDA)
**a) Churn Distribution**

      - Around **20%** of customers churned.
      - Visual: A bar plot showed a class imbalance (more retained than churned)
      - Business meaning: Churn is not rare but still concentrated in a minority of customers, making early detection valuable.
      
**b) Correlation Heatmap**
     - Features like **Age, Balance, and Geography** showed stronger correlation with churn.
     - **Business meaning**: Older customers and those with high balances are more at risk, signaling dissatisfaction in key revenue-generating segments.
     <img width="617" height="374" alt="image" src="https://github.com/user-attachments/assets/bc049d26-04ee-4c09-bde4-4e355ba44313" />
     
## 4. Data Preprocessing
 - Removed irrelevant identifiers (CustomerId, RowNumber, Surname).
 - Encoded categorical variables (Gender, Geography).
 - Standardized numeric variables for fair comparison.
   
## 5. Modeling
 - **Logistic Regression**: Simple interpretable baseline model.
 - **Random Forest Classifier**: More powerful model capturing non-linear patterns.
 - Train-test split: 80/20.
   
## 6. Evaluation Results
 **Logistic Regression:**
  - Accuracy ~79%
  - Good precision but weaker recall (missed some churn cases).
**Random Forest:**
  - Accuracy ~86%
  - Better balance of precision & recall.
  - Outperformed Logistic Regression in identifying churned customers.
**Confusion Matrix Visuals:**
  - Logistic Regression: Misclassified more churners as “retained.”
  - Random Forest: Captured more true churners.
**Business meaning:**
  - Random Forest is better at flagging customers before they leave, which is more useful for retention strategies.
    
## 7. Feature Importance (Random Forest)
Top predictors of churn:
  1. **Age** – Older customers more likely to churn.
  2. **Balance** – Customers with very high balances churned more often.
  3. **Credit Score** – Lower scores linked to higher churn.
  4. **Geography** – Certain regions had higher churn rates.
**Business meaning:**
  - **Older, high-balance customers** are key churn risks → This is surprising since these are valuable clients. They may feel under-served or find better alternatives.
  - **Regional differences** highlight the need for localized product improvements or marketing strategies.
    
## 8. Conclusion & Product Insights
  - Predictive modeling can identify **at-risk customers with ~86% accuracy.**
  - **Product Actions:**
            - Create **personalized retention campaigns** for high-balance, older customers.
            - Launch **region-specific offers** in high-churn geographies.
            - Introduce **early engagement nudges** (e.g., rewards, in-app tutorials) for new customers at risk.
  - **Impact Potential**: If the company can intervene with the top 20% high-risk customers, it could reduce churn by 10–15%, directly improving revenue and customer lifetime value (LTV).




