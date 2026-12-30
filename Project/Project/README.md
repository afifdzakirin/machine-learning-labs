# Kuala Lumpur Weather Data Analysis

This project applies data-science methods to the included Kuala Lumpur daily weather dataset (`KL Weather 2019 - 2023.csv`). It was produced for machine-learning coursework to practice preparing real data, comparing models, and communicating results with plots.

## Assignment and purpose

The project asks students to analyze weather data using multiple techniques, explain model choices, and interpret the outputs. The notebook combines clustering and dimensionality reduction with a regression task and time-series exploration.

## Analysis

- Prepare data, handle missing values, and scale numerical features.
- Apply K-Means clustering and use elbow/silhouette analysis to inspect cluster counts.
- Use PCA to visualize high-dimensional weather features.
- Fit a linear regression model for UV-index prediction and compare actual and predicted values.
- Visualize temperature over time and decompose the series into trend, seasonal, and residual components.
- Explore relationships among numerical features with a correlation heatmap.

## Technology

- Python 3, Jupyter, NumPy, pandas
- scikit-learn, Matplotlib, seaborn
- Plotly for the interactive regression visualization
- statsmodels for seasonal decomposition

## Run

Install Jupyter and the libraries listed above, open `project.ipynb`, and run its cells from top to bottom. Keep `KL Weather 2019 - 2023.csv` beside the notebook or update the path in its data-loading cell. The generated `3D_Linear_Regression_Plot.html` can be opened in a browser.
