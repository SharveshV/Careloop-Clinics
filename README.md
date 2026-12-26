# CareLoop Clinics — No-Show Guard
Repository link : https://github.com/SharveshV/Careloop-Clinics

An end-to-end capstone project analyzing missed appointments across eight outpatient clinics in six Indian cities. The workflow cleans booking data, investigates no-show patterns with MySQL, builds an appointment risk model, and uses Gemini to structure call-centre notes into follow-up reasons.
  
## Key findings:
--218 of 990 appointments were missed (22.0%).
--No-show rate was 30.8% without a reminder and 15.3% with one.
--Bookings 31+ days ahead: 60.5% (26 of 43). Bookings 1-7 days ahead: 16.2%.
--Gomti Nagar had the highest clinic rate: 33.3% of 90 appointments.

## Model:

CareLoop clinics: the Logistic regression was chosen: it ties with the tuned forest and is simpler.
                  At a 0.35 threshold on the random test split: ROC-AUC 0.79, precision 0.57,
                  recall 0.57, with 49 of 198 appointments flagged. On a time-based split
                  (latest 20% held out): ROC-AUC 0.83, precision 0.56, recall 0.52.

Call-note classification
The first 10 notes were processed (one was blank). Gemini matched the
hand-assigned label on [X] of 9. This is a demonstration, not an evaluation.

## Repository contents

```text
.
├── README.md
├── 01_ingest_clean.ipynb
├── rejected_rows.json
├── appointments_clean.csv
├── clinics_enriched.csv
├── load_data.sql
├── 02_queries.sql
├── 03_model.ipynb
├── test_risk_scores.csv
├── 04_genai.ipynb
├── notes_analysed.csv
└── data/
    ├── appointments.csv
    ├── clinics.csv
    └── followup_notes.csv
```

The files in `data/` are the original inputs and should remain unchanged. The notebooks and SQL scripts create or use the derived files shown above.

## Running the project

1. Run `01_ingest_clean.ipynb` in Google Colab to create the cleaned appointments, enriched clinics, and rejected-row report.
2. In MySQL Workbench with MySQL 8, create or select the `noshoguard` schema. Run `load_data.sql`, then run `02_queries.sql`. The clinics are loaded before appointments because `appointments.clinic_id` references `clinics.clinic_id`. Keep appointment IDs as strings, including their leading letters and zeros.
3. Run `03_model.ipynb` to compare models, choose the model and threshold, and create `test_risk_scores.csv`.
4. Run `04_genai.ipynb` to analyze the first 10 notes and create `notes_analysed.csv`. Enter the Gemini API key at runtime; never include it in the notebook source or repository.

## Limitations

- The 10 notes are an illustration and cannot establish the real reasons for missed appointments clinic-wide.
- The train/test split is random, not past-to-future, so the evaluation does not show how the model will perform on future appointments.
- The alert threshold depends on the front desk's call capacity and should be recalibrated as that capacity changes.

## Reproducibility

Use the random seeds and split settings specified in the project brief. Metrics may vary slightly across library versions; the values above are the brief's reference results.
