# PRODIGY_DS_03
📊 Task 3 of my #ProdigyInfoTech Data Science Internship 📊  In this task, I built a Decision Tree Classifier using R programming to predict whether a customer would purchase a product or service based on demographic and behavioral data. The dataset consisted of User ID, Gender, Age, Estimated Salary, and Purchased

Purchased (binary: 0 = Not Purchased, 1 = Purchased).

🔎 Key Findings from the Decision Tree:
	•	Strongest predictor: Age (main splitting variable).
	•	Secondary predictor: Estimated Salary (relevant for younger customers).
	•	Gender did not appear in the tree, meaning it provided little predictive power.

📈 Customer Behavior Insights:
	•	Younger customers with low salaries → unlikely to purchase.
	•	Younger customers with high salaries (≥ 90,000) → likely to purchase.
	•	Older customers (≥ 45 years) → generally more likely to purchase.

💡 Marketing Implication:
	•	The most promising customers to target are:
	•	Age ≥ 45
	•	Age < 45 with high salaries (≥ 90,000)
	•	Marketing to young, low-salary customers may not be effective.

⸻

✅ Model Performance (Confusion Matrix & Statistics):
—Accuracy: 89.92%
—Sensitivity (Recall for class 0 – not purchased): 87.01%
—Specificity (Recall for class 1 – purchased): 95.24%
—Positive Predictive Value (Precision for class 0): 97.10%
—Negative Predictive Value (Precision for class 1): 80.00%
—Balanced Accuracy: 91.13%
—Kappa Statistic: 0.7884 (strong agreement beyond chance)

👉 This indicates the model is highly accurate, with especially strong performance in identifying non-purchasers (class 0), though slightly weaker in detecting purchasers (class 1).

⸻

📚 Knowledge Gained:
	•	Gained practical experience in building decision tree models using R (rpart and caret packages).
	•	Learned how to interpret decision rules and extract actionable business insights from classification models.
	•	Strengthened skills in evaluating classification performance using confusion matrices, accuracy, sensitivity, specificity, and kappa statistics.
	•	Improved understanding of how to link data-driven findings to real-world marketing strategies.

This task provided hands-on exposure to applying machine learning in customer behavior prediction and demonstrated how data science can support targeted marketing decisions.




![image](https://github.com/user-attachments/assets/4df23169-0132-4cd0-a6e5-dd270222d000)
![image](https://github.com/user-attachments/assets/bece0c73-a8a4-464c-a488-f4bad83da9eb)
![image](https://github.com/user-attachments/assets/335b1692-bcdf-4dbf-ada2-bd4867b0c09a)
![image](https://github.com/user-attachments/assets/c43e9230-4520-4455-bb46-2ae713b68187)
![image](https://github.com/user-attachments/assets/328584d3-aeb2-42b0-817c-833302f5a889)

R codes used for the completion of the project below

library(rpart)
library(rpart.plot)
library(caret)
data = read.csv("C:/Users/USER/Desktop/Project-3-data.csv")
data
data$Purchased = factor(data$Purchased, levels = c(0,1))
data$Gender = factor(data$Gender)
set.seed(123)
trainIndex = createDataPartition(data$Purchased, p=0.7, list = FALSE)
train = data[trainIndex,]
test = data[-trainIndex,]
tree_model = rpart(Purchased ~ Gender + Age + EstimatedSalary, data = train, method = "class")
tree_model 
rpart.plot (tree_model, type = 3, extra = 102, fallen.leaves = TRUE)
predictions = predict(tree_model, test, type = "class")
predictions
conf_matrix = confusionMatrix(predictions, test$Purchased)
conf_matrix
