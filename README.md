# Diabetes Risk Check

A Flask app that estimates diabetes risk from a few simple inputs, explains
what drove the result, and lets signed-in users track their checks over time.
Trained on the Pima Indians Diabetes dataset (768 women, aged 21+).

> Educational project. The score is a model output, not a diagnosis.

## What's in it

- **Accounts**: register, sign in, sign out. Hashed passwords, CSRF protection,
  account lockout after 5 wrong passwords, safe `next` redirects.
- **Risk check**: BMI calculator, lifestyle sliders that estimate glucose and
  blood pressure (or enter your own readings), animated gauge and health score.
- **Explanation**: exact Shapley values show how much each factor raised or
  lowered your score compared with a typical person in the reference sample.
- **PDF report**: built in the browser with jsPDF, from the check page or any
  saved check on the dashboard.
- **Dashboard**: every check is saved (SQLite) with a trend chart; delete any time.
- **Models page**: cross-validated comparison of all trained models.
esystem (for example free tiers) accounts and
history are lost on redeploy. Use a persistent volume, or swap `db.py` for
Postgres.

## Notes on the model

- Zeros in Glucose, BloodPressure, SkinThickness, Insulin and BMI are treated
  as missing and imputed (KNN) inside the pipeline, using training data only.
- Class weights handle the ~65/35 class imbalance. Because of this the score is
  a model score, not a calibrated probability.
- The best model is chosen by 5-fold cross-validated ROC-AUC.
- Insulin and skin thickness are optional in the UI; blank values are imputed.
- Family history is a yes/no answer mapped to a typical low or high value of the
  dataset's pedigree function.
- The training data is only women of Pima heritage, so results for other groups
  are less reliable.
