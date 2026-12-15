main_readme = """
# Cognifyz Machine Learning Internship

## Tasks Completed

### Task 1: Restaurant Rating Prediction
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

### Task 2: Restaurant Recommendation
- Cuisine-based filtering
- Budget-based filtering
- Restaurant ranking

### Task 3: Cuisine Classification
- Random Forest Classifier
- Cuisine prediction
- Model evaluation

## Technologies
- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Dataset
Zomato Restaurant Dataset
"""

with open("README.md", "w") as file:
    file.write(main_readme)

print("Main README created successfully!")