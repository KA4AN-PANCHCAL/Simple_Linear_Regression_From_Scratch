# Simple_Linear_Regression_From_Scratch


This project demonstrates the fundamental math behind Simple Linear Regression by implementing the algorithm from scratch in Python and comparing the results with the professional sklearn library.



🚀 Overview


The project uses a salary dataset to predict a user's "package" based on their "Years of Experience." It specifically focuses on calculating the Slope (m) and Intercept (c) using the Ordinary Least Squares method.



📊 The Mathematical Foundation



The model follows the linear equation: y = mx + c.

Slope (m): Calculated as the covariance of $x$ and $y$ divided by the variance of $x$.$$m = \frac{\sum (x - \bar{x})(y - \bar{y})}{\sum (x - \bar{x})^2}



$$Intercept ($c$): Calculated using the means of $x$ and $y$ once the slope is known.$$c = \bar{y} - m\bar{x}$$


💻 Implementation Details


The project is divided into two main parts:



1. Manual Implementation (mylr class)

 A custom Python class with two primary methods:fit(x_train, y_train): Manually iterates through the training data to calculate $m$ and $c$.predict(x_test): Uses the calculated parameters to predict values for new data.




 2. Library ComparisonTo ensure accuracy, the same dataset is processed using Scikit-Learn's LinearRegression model.
    
   
   
    Results Comparison:
    
   
    Custom Slope: 9423.815
   
    Library Slope: 9423.815C
    
    ustom Intercept: 24380.201
  
    Library Intercept: 24380.201

   
    🛠️ RequirementsPython  -  NumPy  -  Pandas  -  Scikit-Learn
