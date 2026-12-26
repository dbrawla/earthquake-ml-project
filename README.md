# QuakeWatch: Earthquake Risk Prediction + Live Monitoring

**Live demo:** https://quakewatch.streamlit.app

QuakeWatch forecasts which regions of the world are at risk of a major earthquake (magnitude 7.0+) in the next month, and overlays live earthquakes from the last 48 hours. Built by Team 12 for the UC Davis Machine Learning Student Network (MLSN) showcase, Winter 2026.

## Team

| Name | Role |
|---|---|
| Desiree Bishnoi |  **Product, data and deployment:** defined the problem, goals, and data approach; cleaned and structured the source data; trained and compared Logistic Regression, Random Forest, and XGBoost models in the team notebook; deployed and maintains the live Streamlit app |
| Melissa Perez | **ML pipeline:** built the original 00–09 data and modeling pipeline, repo structure, and evaluation |
| Deema Awni | **Modeling and backend:** moved the models to XGBoost, built the pipeline runner, and added the Flask API and live USGS data |
| Parwaan Virk | **Dashboard design:** designed the dashboard layout and the earthquake risk alerts |
| Mehak Gulati | **Team member** |

## How it works

1. **Data:** [Global Earthquake & Tsunami Risk Assessment Dataset](https://www.kaggle.com/datasets/ahmeduzaki/global-earthquake-tsunami-risk-assessment-dataset) (Kaggle), 2001–2021, downloaded with `kagglehub`.
2. **Grid:** the Earth is split into 0.5° × 0.5° cells, each tracked month by month.
3. **Features:** for each cell and month, recent activity (quake counts over 1, 3 and 6 months), magnitude (max, average), depth, and impact (significance, MMI, CDI).
4. **Labels:** whether a magnitude 7.0+ quake happens in that cell the following month, plus a magnitude class.
5. **Models:** XGBoost classifiers, trained on a time-based split (train before 2015, test after) so the model never sees the future.
6. **Dashboard:** Streamlit + Plotly map of predicted risk, with live quakes (magnitude 4.0+) from the [USGS earthquake feed](https://earthquake.usgs.gov/fdsnws/event/1/).

## Results

- The probability model reaches a **ROC-AUC of about 0.70** on the test period (0.5 is random guessing).
- The model's scores first came out inverted (ROC-AUC 0.30). Spotting and correcting that inversion was a key finding.
- XGBoost outperformed a Random Forest baseline (about 70% vs. 65% accuracy).

## Limitations

- The dataset only covers large quakes (782 events), so months with no activity are missing and the test set is small.
- Predictions cover only cells with activity in the most recent month of data, so the map currently shows few regions.
- No fault-line or tectonic-plate data is used yet.

## Run it yourself

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
# macOS only: XGBoost needs OpenMP
brew install libomp

python pipeline/run_all.py      # download data, train models, write predictions
streamlit run streamlit_app.py  # open the dashboard locally
```

## Project structure

```
pipeline/         00–09: download, preprocess, grid, features, labels, train, predict, evaluate
streamlit_app.py  live dashboard (deployed)
outputs/          latest predictions used by the dashboard
Earthquake.ipynb — original team notebook (Winter 2026), with each section labeled by author
```
