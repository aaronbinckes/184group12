Parkinson's Voice Telemonitoring Project

To run the demo, open project.ipynb from this folder and run all cells (about 3 seconds).
The demo compares two saved gradient boosting models on nine held-out recordings (illustrative examples from fold 1 only) and shows the full five-fold results.
The full five-fold evaluation across all 42 patients is in src/rr.ipynb.

project.ipynb - Runnable demo: loads the saved models and sample recordings, shows good and poor predictions, and the full evaluation results.
project.html - Executed HTML copy of project.ipynb with all outputs. 
project.pdf - Github doesn't execute the html file so I am including this just in case
one_Day_boosting.joblib - Saved gradient boosting model trained with one baseline day.
current_voice_boosting.joblib - Saved gradient boosting model trained on current voice features only.
demo_recordings.csv - Nine held-out recordings with the features used by the demo.
results_summary.csv - Patient-averaged MAE for all model and input combinations, produced by src/rr.ipynb.
src/rr.ipynb - Full feature engineering, model training, five-fold evaluation, extra checks quoted in the final report (confidence intervals, RMSE, results without patient 36, per-fold and follow-up-period breakdowns, three fixes for ridge), and figures.
src/voice_history_model_comparison.png - Figure comparing the six model and input configurations.
src/parkinsons_updrs.data - UCI Parkinson's Telemonitoring dataset.
src/parkinsons_updrs.names - Dataset description and variable definitions.

Software: Python 3, Jupyter, pandas, NumPy, scikit-learn 1.5.1 (needed to load the saved models), Matplotlib, and joblib.
