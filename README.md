# Linear Regression From Scratch Using NumPy

## About the Project

This is my Machine Learning assignment on **Linear Regression from Scratch using NumPy**.

In this project, I implemented Linear Regression without using Scikit-learn for model training. I used NumPy to understand how Linear Regression works internally.

I have implemented both Simple Linear Regression and Multiple Linear Regression.

## Dataset

For this project, I used the **California Housing Dataset**.

The dataset contains information about houses in California, such as:

- Longitude and Latitude
- Housing Median Age
- Total Rooms
- Total Bedrooms
- Population
- Households
- Median Income
- Ocean Proximity

The target variable is `median_house_value`.

## Tools and Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn (only for train-test splitting and comparison)

## Implementation

In this project, I completed the following steps:

1. Loaded the California Housing dataset.
2. Checked and handled missing values.
3. Divided the dataset into training and testing data.
4. Prepared and standardized the input features.
5. Implemented the prediction function using NumPy.
6. Implemented the Mean Squared Error (MSE) cost function.
7. Calculated gradients manually.
8. Implemented Gradient Descent to update model parameters.
9. Tested Simple Linear Regression and Multiple Linear Regression.
10. Plotted the cost function to check model convergence.
11. Calculated test MSE and R² score manually.
12. Compared my results with Scikit-learn Linear Regression.

## Mathematical Formulas

**Hypothesis Function**

h(X) = X × θ

**Mean Squared Error**

MSE = (1/m) × Σ(y - ŷ)²

**Gradient Descent**

θ = θ - α × Gradient

Where:

- θ = Model parameters
- α = Learning rate
- m = Number of training samples
- y = Actual value
- ŷ = Predicted value

## Results

I tested the model using both simple and multiple linear regression.

The model performance was evaluated using:

- Mean Squared Error (MSE)
- R² Score

I also compared my results with Scikit-learn Linear Regression to check whether my implementation was working correctly.

The results and cost convergence graphs are available in the Jupyter Notebook.

## How to Run

1. Download or clone this repository.
2. Open `TASK 1.ipynb` in Jupyter Notebook or Google Colab.
3. Run all the cells one by one.
4. Check the output, model results and graphs.

## Conclusion

Through this assignment, I learned how Linear Regression works internally. I understood the use of the cost function, gradient calculation and gradient descent.

I also learned how to implement a machine learning algorithm using NumPy without depending on a ready-made regression model.

## Author

**Yash Patel**

Machine Learning Assignment
