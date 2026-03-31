# Cluster Analysis (Iris dataset)

Notebook-based exploration of the Iris dataset with clustering algorithms (K-Means, Agglomerative, DBSCAN) and basic evaluation metrics.

## Files
- [main.ipynb](main.ipynb) — walkthrough for loading, scaling, clustering, and evaluating Iris data.
- [Iris-KMeans.csv](Iris-KMeans.csv), [IrisAgglomerativeClustering.csv](IrisAgglomerativeClustering.csv), [Iris-DBSCAN.csv](Iris-DBSCAN.csv) — saved clustering results.
- [requirements.txt](requirements.txt) — Python dependencies.
- [.gitignore](.gitignore) — common Python/Jupyter ignores.

## Setup
1) Create and activate a virtual environment (PowerShell shown):
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```
2) Install dependencies:
```powershell
pip install -r requirements.txt
```

## Usage
Launch Jupyter and open the notebook:
```powershell
python -m jupyter notebook main.ipynb
```
Follow the cells in order; clustering outputs are written to the CSV files listed above.

## Notes
- Tested with Python 3.11+. If you use another version, keep package versions compatible with scikit-learn 1.4+.
- The notebook uses only in-memory Iris data (no external downloads required).
# iris-clustering-analysis
