# British Airways Data Science Job Simulation

My work for the British Airways Data Science job simulation on Forage. It has two tasks:

1. Estimate how many passengers can use each lounge at Heathrow Terminal 3.
2. Predict which customers will complete a booking.

This was a virtual job simulation. I did not work for British Airways.

## Task 1: Lounge eligibility

I grouped 10,000 flights by haul, region and time of day. For each group, I divided the number of eligible passengers by the total number of seats. The result is a [lookup table](outputs/BA_Lounge_Lookup_Table.csv) that can be used with future schedules.

![Lounge eligibility by region](images/lounge_by_region.png)

- About 16.9% of seats on short haul flights are eligible for the Club Lounge (Tier 3), compared with 10.5% on long haul.
- Asia, the Middle East and North America have very similar results.
- Time of day makes little difference.

Terminal 3 has no Concorde Room today, so Tier 1 only shows possible demand. The table uses seats, not actual passengers, so it assumes full flights.

## Task 2: Booking prediction

The data has 50,000 rows, and only 15% are completed bookings. I added features such as weekend flight, time of day and number of extras, then compared Random Forest and XGBoost with 5-fold cross-validation.

The final model is XGBoost with extra weight on completed bookings. Results on 5,000 test rows:

| Measure | Plain XGBoost | Final model |
|---|---|---|
| Completed bookings found (recall) | 14% | 78% |
| "Will book" predictions that were right (precision) | 50% | 30% |

The final model has a ROC AUC of 0.795.

![Confusion matrix](images/confusion_matrix.png)

The final model finds most completed bookings, but 7 out of 10 customers it picks do not book. It could help choose who to send a low cost offer to, but it is not accurate enough to forecast bookings.

![Top features](images/feature_importance.png)

The country where the booking was made matters most, followed by the route. This shows what the model uses, not what causes someone to book.

## Files

| Path | What it is |
|---|---|
| `notebooks/01_lounge_lookup_table.ipynb` | Task 1 table and charts |
| `notebooks/02_booking_data_prep.ipynb` | New features for Task 2 |
| `notebooks/03_random_forest_tests.ipynb` | First tests with Random Forest |
| `notebooks/04_booking_model.ipynb` | Model comparison and final model |
| `outputs/` | Lounge lookup table in CSV and Excel |
| `data/` | Datasets for both tasks |

## How to run

The notebooks were run with Python 3.12.

1. Install the packages: `pip install -r requirements.txt`
2. Run the notebooks in order from the `notebooks` folder.
