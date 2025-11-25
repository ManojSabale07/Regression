1. What is Simple Linear Regresion?
   - Regression : Establishing realationship between 2 variables.
   - Linear Regression: Captures linear relationship.
   - Simple Linear Regression(SLR) determines the strength and characteristics of a ralationship between an independent variable(X) and a dependent
     variable(Y).
   - Types:
     - Positive regression:
           Predicted value(Y) increases with increasing X.
           Example: Predicting the price of house(Y) based on area or number of rooms(X)
     - Negative regression:
           Predicted value(Y) decreases with increasing X.
           Example: Years left(survival rate)(Y) based on alcohol consumption(X)
     - y = c + mx
           where
               m --> slope (y2-y1/x2-x1)
               c --> intercept (point where line cuts y-axis(x=0))
     - Alternative forms:
           y = bo + b1x
           h0(x) = 0o + 01x
     - (m,c), (bo,b1), (0o,01) --> coefficients
     - Example:
           Prediction of house price based on number of rooms
           Prediction of Selling price of house based on Age of car

2. What are the key assumptions of Simple Linear Regression?
    - Linearity: linear relationship between X and Y.
    - Homoscedasticity: constant variance across the residuals.
    - Independent residuals: residuals must be independent to each other.
    - normality of residuals: residuals must be normally distributed
    - Absence of outliers

3. what does the coefficient m represent in the equation Y = mx + c?
    - m represents the slope of the line.
    - m = (y2-y1)/(x2-x1)
    - slope provides usefull interpretations

4. what does the coefficient c represent in the equation Y = mx + c?
   - c represents the intercept.
   - Point where the line cuts the y axis.
   - In simple words, point where x = 0.
   - interpretations are mathematically required, usually are meaningless or not useful.

5. How do we calculate the slope m in Simple Linear Regression?
    - Formula :
          m = (y2-y1)/(x2-x1)

6. What is the purpose of least squares method in Simple linear regression?
    - It minimizes the sum of the squared residuals (errors) between the observed Y values and the predicted Y values.
    - It finds the best-fitting line by minimizing the total squared error.
    - Formula: ∑(Y(actual) - Y(predicted))^2

7. How is the coefficient of determination(R^2) interpreted in Simple Linear Regression?
    - R² measures the proportion of the variance in the dependent variable (Y) that is explained by the independent variable (X) in a simple linear
      regression model.
    - In simple terms:
        R² = 0.80 → 80% of variation in Y is explained by X
        R² = 0.20 → Only 20% is explained, 80% is unexplained (noise)
    - It quantifies how well the regression line fits the data.
    - Features:
          - Range: [0,1].
          - Higher R^2 => Better fit.
          - Only measures linear fit.

8. What is Multiple Linear Regression?
    - Establish linear relationship between one dependendent variable and 2 or more independent variable.
    - Equation:
          Y = Bo + B1x1 + B2x2 + B3x3 + ..........Bnxn
    - Estimates coefficients using methods like least squared error.
    - Examples:
          Prediction of House price based on area of house, number of rooms, parking space.
          Prediction of Selling price of car based on Age, rpm(rotation per minute).

9. What is the main difference between Simple and Multiple linear regression?
    - Single Linear Regression:
          Uses only one independent variable(X).
          Models linear relationship between X and Y.
          y = Bo + B1x
      - Multiple Linear Regression:
            Uses 2 or more independent variables.
            Models how multiple factors effect the Y(Predicted value).
            Y = Bo + B1x1 + B2x2 + B3x3 + ..........Bnxn

10. What are key assumptions of Multiple Linear Regression?
    - Linearity:
          Linear relationship between the dependent and independent variables.
    - Homoscedasticity:
          constant variance of the residuals across all levels of predicated values.
    - Normality of residuals:
          Residuals must be normally distributed.
          Non normal distribution indicates -:
              outliers
              missing values
              non linear relationship
    - Independence of residuals:
          Residuals must be independent of each other.
    - No(or low) multicollinearity:
          features should not be strongly correlated.
    - Absence of outliers

11. What is hetroscedasticity, and how does it effect the results of a multiple linear regression model?
    - Heteroscedasticity means the variance of residuals is not constant. It does not bias the regression coefficients, but it makes standard errors
      unreliable, which corrupts p-values, confidence intervals, and hypothesis tests. As a result, significance testing becomes invalid and
      predictions become less precise.


12. How can you improve a Multiple Linear Regression model with high multicollinearity?
    - Removing/combining the correlated features.
    - Use dimensionality reduction like PCA.
    - Use regularized models like LASSO

13. What are common techniques for transforming categorical variables for use in regression model?
    - Regression models require numeric inputs, so categorical variables must be converted into numerical format. The standard techniques are -:
      One hot encoding(Dummy variables):
          Creates a separate binary column (0/1) for each category.
          Most appropriate for linear regression.
      Label Encoding:
          Assigns an integer to each category (A->0, B->1, C->2).
          Simple but not suitable for linear regression because it introduces artificial order.
      Ordinal Encoding:
          Used when categories have natural order:
              Low → 1
              Medium → 2
              High → 3
          Valid only when the order carries meaning.
      Target Encoding:
          Replace categories with the mean value of the target variable for that category.
          Useful in high-cardinality features.
          Risk: overfitting if not regularized.
      Binary Encoding
          Convert categories to binary code combinations.
          Useful for large numbers of categories.
          Example:
              7 categories → binary representation using only 3 columns.
      Frequency / Count Encoding:
          Replace each category with the number of times it appears.
              Category A → 120
              Category B → 35
          Works well for tree models; less ideal for linear regression unless scaled.

14. What is the role of interaction terms in Multiple linear regression?
    - 1. To capture the combined effect of two predictors
    Interaction terms allow the model to represent cases where the effect of one independent variable depends on the level of another.
    Without interaction terms, the model assumes all predictors act independently and additively.
      2. To model non-additive relationships
    A standard MLR models:
        Y = Bo + B1X + B1X2
    This forces the assumption that:
    Impact of X1 is constant regardless of X2
    Impact of X2 is constant regardless of X1
    Interaction terms allow:
        Y = Bo + B1X1 + B2X2 + B3(X1*X2)
    This means: Effect of X₁ changes depending on the value of X₂ (and vice versa).
      3. To improve model accuracy when variables influence each other
    Interaction terms reveal relationships the basic linear model would otherwise miss.
      4. To interpret conditional effects
    With an interaction term:
    The slope of one variable depends on the value of another variable.
    Coefficients must be interpreted jointly, not individually.

15. How can the interpretation of intercept differ between simple and multiple linear regression?
    - Interpretation of SLR:
              Y = Bo + B1X
      B1(Slope/coefficient of X)
          for every 1 unit increase in X, Y increases by B1 units on an average.
      Bo(intercept)
          Average value when X = 0
          Mathematically required, conceptually useless
      Example -> Predictions of house price based on area
          Y = 2 + 1.6(Area)
      interpretation,
          For every 1 unit increase in Area, the price of house increases by 1.6 units on an average.
          Average price of house when area = 0 is 2 lakhs => useless or meaningless interpretation

    - interpretation of MLR:
              Y = Bo + BjXj
      Key rule : Every coefficient is interpreted keeping all other features/variable constant
          Generalized prediction : For every 1 unit increase in Xj, Predicted value Y increases by Bj units on an average, while keeping all other
          predictors constant.
      Example --> Selling Price(in lakhs) of car prediction based on rpm and age
              Y = 3 - 0.52(age) + 2.5(rpm)
      Interpretations,
          For every 1 unit increase in age of car, the selling price of car decreases by 0.52 units on an average, keeping rpm constant.
          For every 1 unit increase in rpm, the selling price of car increases by 2.5 units on an average, keeping the age constant.
          Average selling price of car when both rpm and age is constant(0) is 3 lakhs
   
16. What is the significance of the slope in regresion analysis, and how does it affect predictions?
    - The slope measures the rate of change in the dependent variable (Y) for a one-unit change in the independent variable (X).
      If the slope is:
          Positive → Y increases as X increases
          Negative → Y decreases as X increases
          Zero → No linear relationship
      It quantifies how strongly and in what direction X influences Y.
    - The slope determines the direction and strength of the linear relationship
      A larger magnitude (positive or negative) means a stronger influence on Y.
      Example:
          Slope = 5 → Every 1-unit increase in X increases Y by 5 units.
    - The slope is essential for making predictions
      Prediction formula:
          Y = Bo + B1X
      where B1 --> Slope
      If the slope is incorrect or estimated poorly:
          Predictions will be inaccurate
          Trend/direction will be wrong
          Interpretation of variable importance becomes invalid.
    - The slope helps test significance
      Using p-value and t-test, we check:
          Ho : B1 = 0
      If slope is NOT statistically significant --> variable has no meaningful predictive value.

17. How does the intercept in a regression model provide contect for the relationship between variables?
    - The intercept provides the baseline value of the dependent variable when all predictors are zero. It gives context by anchoring the regression
      line and showing where predictions start, allowing the slopes to describe how each variable changes Y from that baseline.
      
18. What are the limitations oh using R^2 as a sole measure of models performance?
    - R² always increases when more predictors are added
    - R² does NOT indicate whether the model is appropriate
    - R² does NOT measure predictive accuracy
    - R² is not meaningful for non-linear relationships
    - R² cannot detect bias or model misspecification
    - R² ignores the scale of errors

19. How would you interpret a large standard error for a regression coefficient?
    - Interpretation of large standard error:
      1. The coefficient is estimated with high uncertainty -
      A large standard error means the model is not confident about the coefficient’s true value.
      Small changes in data could drastically change the coefficient.
      2. The variable is likely not statistically significant -
      The t-value becomes small:-
          Small t → large p-value → the predictor likely does not have a meaningful effect.
      3. It often indicates multicollinearity -
      Highly correlated predictors inflate standard errors.
      This makes the model unstable and makes coefficients unreliable.
      4. Confidence intervals become very wide
      Wide intervals mean the coefficient could be:
        positive
        negative
        close to zero
      So its effect on the model is unclear.
      5. Predictions involving that coefficient become unreliable -
      Any prediction using that coefficient inherits its instability.

20. How can hetroscedasticity be identified in residual plots, and why is it important to address it?
    - Heteroscedasticity means the variance of residuals is not constant. It does not bias the regression coefficients, but it makes standard errors
      unreliable, which corrupts p-values, confidence intervals, and hypothesis tests. As a result, significance testing becomes invalid and
      predictions become less precise.
    - Heteroscedasticity is identified in residual plots when the spread of residuals increases or decreases with fitted values (funnel or cone shape).
    - It must be addressed because it makes standard errors, p-values, and hypothesis tests unreliable, even though coefficients remain unbiased.

21. What does it mean if multiple linear regression model has a high R^2 but low adjusted R^2?
    - The model contains irrelevant or useless predictors:
          Adjusted R² penalizes the addition of predictors that do not improve model performance.
          If it drops significantly while R² stays high
              You have added predictors that do not explain Y.
              They only inflate/increase R² artificially.
    - Overfitting is likely happening:
          High R² + low adjusted R² indicates the model is memorizing noise rather than learning true patterns.
    - R² is misleading in this model(sign of inflation):
          R² always increases or stays the same when variables are added. So a high R² here is not a sign of quality; it’s a sign of inflation.
          Adjusted R² reveals that the model’s explanatory power is actually poor.
      
22. Why is it important to scale variables in multiple linear regression?
    - To ensure all predictors are on comparable scales
    - To stabilize coefficient estimation
    - To reduce effects of multicollinearity
    - Essential when using regularization (Ridge, Lasso, ElasticNet)
    - essential for fair interpretation of variable importance.
23. What is a polynomial regression?
     - Captures non linear patterns like curves, bends, u shape, inverted u shape etc
     - models relationship between variables using polynomial terms(X^2, X^3).
     - Adding polynomial terms increases models complexity:
           Degree 1 --> linear
           Degree 2 --> parabola
           Degree 3 --> S shape
    - Interpretation of indivisual coefficients is difficult as:
          Bo --> Linear effect
          B1 --> Curvature effect
          B2 --> twist effect
    - Interpretation focusses on shape instead of indivisual coefficients which are hard to interpret
    - As degree increases, risk of overfitting increases
24. How does polynomial regression differs from linear regression?
    - Linear regression captures linear patterns whereas polynomial regression captures non linear patterns(Curves, bends, U shape).
    - Linear regression models determine the strength and characteristics of relationship between independent variable and predictors using linear
      terms whereas polynomial regression models relationship using polynomial terms.
    - predictors in polynomials are highly correlated to each other as compared to that of predictors in linear regression resulting in
      multicollinearity which inflates the variance making coefficients unstable.(handled usingg regularization i.e lasso, ridge)
    - Linear regression:
          Simple Linear Regression:
              Y = Bo + B1X
          Multiple Linear Regression:
              Y = Bo + B1X1 + B2X2 + B3X3 + ........... BnXn
    - Polynomial regression:
          Simple Polynomial Regression:
              Degree n --> Bo + B1X + ............... + BnX^n
          Multiple Polynomial Regression:
              Degree 2 --> Bo + B1X1 + B2X2 + B3X3 + B4(X1)^2 + B5(X2)^2 + B6(X3)^2 + B7(X1)(X2) + B8(X2)(X3) + B9(X1)(X3)

25. When is the polynomial regression used?
    - Polynomial regression is used when the relationship between the independent variable(s) and the dependent variable is non-linear, but can be
      modeled by a smooth curve.
      Specifically, it is used when:
        - Non linear patterns like curves, bends, U shape, inverted U shape
        - Linear regression underfits the data
        - to model smooth non-linear effects without using complex ML models like Neural networks, decision trees, splines etc

26. What is the general equations for polynomial regression?
    - Simple Polynomial Regression:
          Degree n --> Bo + B1X + ............... + BnX^n
    - Multiple Polynomial Regression:
          Degree n --> Bo + ∑Bi(Xi) + ∑Bii(Xi)^2 + ∑Bij(Xi)(Xj) + ............ (upto all terms degree n)

27. Can polynomial regression be applied to multiple variables?
     - Yes, Polynomial regression can be applied to multiple variables
     - Multiple Polynomial Regression:
          Degree n --> Bo + ∑Bi(Xi) + ∑Bii(Xi)^2 + ∑Bij(Xi)(Xj) + ............ (upto all terms degree n)

28. What are limitations of polynomial regression?
    - Overfitting:
        As the degree increases, model memorizes the training data resulting in overfitting.
    - Multicollinearity:
        Polynomial terms are highly correlated to each other resulting in multicollinearity which inflates the varaince making coefficients unstable.
    - Sensitive to outliers
    - Hard to interpret:
        Indivisual coefficients are difficult to interpret due to its complex distributions
          B0 --> Linear effect
          B1 --> Curvature effect
          B2 --> Twist effect
        Interpretation focusses on shape insted of indivisual coefficients
    - Computationally expensive

29. What methods can be used to evaluate model fit when selecting the degree of a polynomial?
    - Train–Test Split
        Fit models with degree 1, 2, 3, …
        Evaluate performance on the test set.
        Choose the degree with the lowest test error (MSE, RMSE, MAE).
    - Cross-Validation (K-Fold CV):
        This is the most reliable method.
        Procedure:
            Try degrees: 1, 2, 3, …
            Perform k-fold CV for each degree
            Compute average validation error
        Choose degree = one with minimum CV error.
    - Adjusted R²
        Unlike R², adjusted R² penalizes unnecessary polynomial terms.
            If adjusted R² increases → model improves
            If adjusted R² drops → degree too high
        Never use R² alone.
    - Residual Plots:
        Check whether adding polynomial terms:
            reduces curvature in residuals
            removes patterns
            makes residuals more random
        If residuals still show patterns → degree too low.
        If residuals start showing wild swings → degree too high.
    - Regularization Models (Ridge/Lasso):
        You can generate high-degree polynomial features but use regularization to control overfitting.
        The model will naturally suppress unnecessary terms.
    - Validation Curve (Error vs. Degree Plot):
        Plot:
            x-axis: polynomial degree
            y-axis: validation error
        Look for the elbow point, where error stops decreasing → ideal degree.
    - Information Criteria (AIC / BIC):
        These penalize model complexity.
            AIC (Akaike Information Criterion)
            BIC (Bayesian Information Criterion) — heavier penalty for complexity.
        Lower AIC/BIC → better model.
        These are widely used in statistical modeling.

30. Why is visualization important in polynomial regression?
    - To Detect Whether a Polynomial Is Actually Needed
    - To Identify Overfitting or Underfitting
    - To Select the Right Degree of Polynomial
    - To Understand the Model’s Behavior Outside the Data Range (Extrapolation)
    - To Inspect Residual Patterns
    - To Improve Interpretability

# 31. How is polynomial regression implemented in python?

import numpy as np
from sklearn.preprocessing import PolynomialFeatures
from sklearn.linear_model import LinearRegression

# Sample data
X = np.array([1, 2, 3, 4, 5]).reshape(-1, 1)  # feature
y = np.array([2, 5, 10, 17, 26])              # target

# 1) Create polynomial features (degree = 2)
poly = PolynomialFeatures(degree=2, include_bias=True)
X_poly = poly.fit_transform(X)
# X_poly now contains: [1, X, X^2]

# 2) Fit linear regression on polynomial features
model = LinearRegression()
model.fit(X_poly, y)

# 3) Make predictions
X_new = np.array([[6], [7]])
X_new_poly = poly.transform(X_new)
y_pred = model.predict(X_new_poly)

print("Coefficients:", model.coef_)
print("Intercept:", model.intercept_)
print("Predictions:", y_pred)
