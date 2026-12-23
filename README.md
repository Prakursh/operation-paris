# Operation Paris: The Ghost Taxi

**IIT Guwahati Coding Club — Machine Learning Recruitment Task**  
Prakursh Sharma

An investigation of taxi-hour records from February–March 2025, covering data quality, exploratory analysis, recurring meeting detection, and forecasting the distance driven in the next hour.

## Project overview

| Mission | Notebook | Approach |
| --- | --- | --- |
| 1. Data cleaning | `260106052_cleaning.ipynb` | Detect and correct eleven data-quality issues using physical constraints, consistency checks, and distributional evidence. |
| 2. Exploratory analysis | `260106052_eda.ipynb` | Compare train/test distributions, investigate hourly and weekly patterns, examine zone behaviour, identify an anomalous day, and detect the leaking `shift_total_km` feature. |
| 3. Network detection | `260106052_pattern_detection.ipynb` | Screen qualifying taxi pairs, compare stopping behaviour, and distinguish coincidental meetings from persistent periodic patterns. |
| 4. Prediction | `260106052_model_construction.ipynb` | Compare regression and tree-based models using temporal, historical, and shift-level features. |
| Bonus | `260106052_bonus.ipynb` | Examine scheduled meetings during the test period and relate them to the submitted predictions. |

## Key findings

- **Data integrity:** 26,183 raw training rows were reduced to 25,923 after removing redundant observations. All 5,798 test row identifiers were preserved.
- **EDA:** 13 February showed a widespread decline in recorded taxi activity. The evidence supports reduced observed fleet size, although the records alone cannot distinguish an external event from incomplete coverage.
- **Leakage:** `shift_total_km` contains the full shift total in training but reflects the visible prefix in test. It was excluded from the model.
- **Network:** taxi 9 is the strongest Ghost candidate, while taxis 426 and 339 are associated with the Contact. Ten qualifying meetings follow a 48-hour cadence at La Defense at 03:00.
- **Bonus:** three directly observed and two inferred meetings extend the pattern into the test period. The supporting evidence is in [260106052_bonus.md](260106052_bonus.md).

## Model performance

The prescribed validation split uses shifts starting **1–17 February** for fitting and **18–21 February** for validation. Preprocessing is fitted on the fitting partition, and historical features use only current or earlier observations from the same taxi.

| Model | Validation MAE (km) |
| --- | ---: |
| Persistence baseline | 8.650573 |
| Hour-spline regression | 6.972083 |
| Median regression | 6.595065 |
| Tuned gradient boosting | 6.532941 |
| XGBoost | 6.544254 |
| CatBoost | 6.559755 |
| **Final ensemble** | **6.527348** |

The final ensemble combines 60% absolute-error gradient boosting, 20% XGBoost, and 20% median regression. Its validation MAE is 24.54% below the persistence baseline.

The fixed chronological validation split is required by the task. Repeated model selection on the same period may nevertheless introduce selection bias; additional expanding-window validation within the fitting period would help assess robustness. The hidden test MAE is not reported here.

## Reproduce the workflow

**Python version:** 3.12.10

From the repository root, create an isolated environment and install the recorded dependencies.

Windows (PowerShell):

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Run the notebooks from the repository root using the virtual environment as the notebook kernel. In VS Code, select the `.venv` interpreter/kernel.

Ensure the original task files `train.csv`, `test.csv`, and `sample_submission.csv` are in the project root. If they are not included in the repository, obtain them from the organizers.

Execute the notebooks in order:

1. `260106052_cleaning.ipynb` — generates `train_cleaned.csv` and `test_cleaned.csv`.
2. `260106052_eda.ipynb`
3. `260106052_pattern_detection.ipynb`
4. `260106052_model_construction.ipynb` — fits the final models and generates `submission.csv`.
5. `260106052_bonus.ipynb` — evaluates the bonus meeting evidence.

## Deliverables

- [Report](260106052_Operation_Paris_Submission_Report.pdf) — five-page summary of the cleaning log, EDA, network evidence and modelling.
- [submission.csv](submission.csv) — 1,334 required predictions in the format `row_id,next_hour_km`.
- [260106052_bonus.md](260106052_bonus.md) — bonus mission findings.
- [requirements.txt](requirements.txt) — pinned environment dependencies.
