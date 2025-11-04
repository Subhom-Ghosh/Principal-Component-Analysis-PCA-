# Principal-Component-Analysis-PCA-

1. Import Libraries
This section imports the necessary libraries: numpy for numerical operations, pandas for data manipulation, StandardScaler from sklearn.preprocessing for feature scaling, PCA from sklearn.decomposition for dimensionality reduction, train_test_split from sklearn.model_selection for splitting data, LogisticRegression from sklearn.linear_model for the classification model, and confusion_matrix from sklearn.metrics for model evaluation. matplotlib.pyplot and seaborn are imported for visualization.

2. Create and Load Data
A sample dataset is created using a dictionary and then loaded into a pandas DataFrame. The dataset contains 'Height', 'Weight', 'Age', and 'Gender' information.

3. Separate Features and Target
The features (independent variables) are separated from the target variable (dependent variable, 'Gender').

4. Scale Features
The features are scaled using StandardScaler to standardize them by removing the mean and scaling to unit variance. Note: In the original notebook, df was used for scaling which includes the target variable 'Gender'. It's generally recommended to only scale the features X.

5. Apply PCA and Train Model
PCA is applied to reduce the dimensionality of the scaled features to 2 components. The data is then split into training and testing sets. A Logistic Regression model is trained on the training data.

6. Evaluate Model
A confusion matrix is generated to evaluate the performance of the Logistic Regression model. A heatmap is used to visualize the confusion matrix.

7. Visualize Data
This section visualizes the data before and after PCA. The first plot shows the first two standardized features, and the second plot shows the data projected onto the first two principal components. The points are colored according to the target variable (Gender).
