# Machine Learning Coursework

Jupyter notebooks for machine-learning labs and a Kuala Lumpur weather-data project.

## Assignment and purpose

The coursework explores data preparation, unsupervised learning, dimensionality reduction, regression, and time-series analysis. The notebooks use visual and quantitative checks to explain model behavior and evaluate results rather than packaging a standalone application.

## Included work

- `Machine Learning/Machine Learning/LabEnhancement_KMeans ipynb.ipynb` - K-Means concepts, cluster visualization, elbow and silhouette analysis, and constrained K-Means.
- `Machine Learning/Machine Learning/project.ipynb` - clustering and PCA lab work.
- `Project/Project/project.ipynb` - analysis of the included Kuala Lumpur daily weather dataset, including preprocessing, clustering, PCA, UV-index regression, temperature time-series decomposition, and correlation plots.
- `Project/Project/3D_Linear_Regression_Plot.html` - exported interactive visualization.

## Technology

- Python 3 and Jupyter
- NumPy, pandas, Matplotlib, seaborn, scikit-learn
- `k-means-constrained` for the constrained clustering lab
- Plotly and statsmodels for interactive plots and time-series decomposition

## Run

Install Jupyter and the libraries above, open the repository in JupyterLab/Notebook, and run the notebook cells in order. Open the weather-project notebook from `Project/Project/` so its adjacent CSV file is easy to locate; adjust any dataset path in a notebook if your Jupyter working directory differs.

The project-focused notebook also has its own guide at `Project/Project/README.md`.
