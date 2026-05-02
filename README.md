# Lung Cancer Final Deliverable

This workspace contains the final deliverable for the lung cancer risk prediction project.

The final notebook now uses:
- `symptoms_score` as an aggregated respiratory-distress feature
- `pack_years` as the sole cumulative smoking-exposure variable
- SMOTE applied only to training data inside the modeling workflow

## Project Structure

- `data/raw/lung_cancer.csv` - dataset used for EDA and modeling
- `notebooks/01_eda_previous.ipynb` - prior EDA notebook copied into the project
- `notebooks/02_final_modeling_and_inference.ipynb` - final notebook for Checkpoint 4
- `Lung_Cancer_Checkpoint_4_Presentation.pptx` - final slide deck for submission
- `reports/figures/` - plots exported by the final notebook
- `reports/` - tables exported by the final notebook
- `requirements.txt` - Python packages required to run the notebook outside the bundled environment

## Project Context

- Dataset source: <https://www.kaggle.com/datasets/dhrubangtalukdar/lung-cancer-prediction-dataset>
- Mid-progress Medium post: <https://medium.com/@26100101/from-pack-years-to-prevention-cleaning-and-eda-for-explainable-lung-cancer-risk-stratification-c12ede2abbd5>

## How To Run

1. Open `notebooks/02_final_modeling_and_inference.ipynb`.
2. Run the cells from top to bottom.
3. If your Python environment does not already have the required packages, install them with:

```powershell
pip install -r requirements.txt
```

The notebook can also use the local `.vendor` folder when present, but that local bundle was prepared with Python 3.12. If you open the notebook with a different kernel such as Python 3.13, install the dependencies into that environment instead of relying on `.vendor`.
