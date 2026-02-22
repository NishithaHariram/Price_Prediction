EXPLANATION:
	The given project predicts the price of a car based on some features such as mileage, vehicle age, fuel type, seller type, max power, transmission type.
	It uses the data set called "CarDehko", which contains the training values of cars. Where all the car features are data and target column is the "selling price".
	We perform data visualization on the data to understand it more clearly, both univariate and bivariate analysis on both numerical and categorical data.
	We used technique like "getdummies" to convert all categorical values into integer values such that plotting of the data would be possible
	After which we plotted various graphs from line to bar to histograms, that compared values from brand names, car names, mileage, kilometer driven to selling price.
	After we implemented ML Models to create a predictive model, we used metrics such as R^2 score, mean squared error, mean absolute error, explained variance score to determine which ML model creates the best model.
	Finally, we are creating a pickle file where all the data for this predictive model is stored, i.e. the model names, their metric values, so that any values obtained from the user can be used to predict a selling price.

MODELS IMPLEMENTED:
	We use models such as Linear Regression, Lasso, Ridge, SVR, Decision Tree Regressor, Random Forest Regressor, Extra Trees Regressor.
	
