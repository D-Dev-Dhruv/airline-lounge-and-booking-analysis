# Airline Lounge and Booking Analysis

British Airways wants to plan lounge space at Heathrow Terminal 3 and understand which customers complete a booking. This project estimates how many passengers can use each lounge and builds a model to predict bookings.

This was done as part of the British Airways Data Science Job Simulation on Forage. This is not work done for British Airways.

## Task 1: Lounge eligibility

I grouped 10,000 flights by haul, region and time of day. For each group, I divided the number of eligible passengers by the total number of seats. The result is a [lookup table](outputs/BA_Lounge_Lookup_Table.csv) that can be used with future schedules.

![Lounge eligibility by region](images/lounge_by_region.png)

- About 16.9% of seats on short haul flights are eligible for the Club Lounge (Tier 3), compared with 10.5% on long haul.
- Asia, the Middle East and North America have very similar results.
- Time of day makes little difference.

Terminal 3 has no Concorde Room today, so Tier 1 only shows possible demand. The table uses seats, not actual passengers, so it assumes full flights.

## Task 2: Booking prediction

The data has 50,000 rows, and only 15% are completed bookings. I added features such as weekend flight, time of day and number of extras, then compared Random Forest and XGBoost with 5-fold cross-validation.

### Handling the imbalance

Because so few bookings are completed, a model can look accurate while missing most of them. I tested two ways to deal with this:

- **SMOTE** creates artificial examples of completed bookings to balance the training data.
- **Class weights** make the model treat each completed booking as more important.

Average results from 5-fold cross-validation on the training data:

| Model | Precision | Recall | F1 | ROC AUC |
|---|---|---|---|---|
| Random Forest | 0.529 | 0.098 | 0.165 | 0.760 |
| XGBoost | 0.470 | 0.125 | 0.197 | 0.777 |
| XGBoost + SMOTE | 0.465 | 0.132 | 0.206 | 0.776 |
| XGBoost + class weights | 0.314 | 0.651 | 0.424 | 0.773 |
| **XGBoost + class weights, smaller trees (final)** | 0.297 | 0.750 | 0.426 | 0.784 |

- Random Forest was right more often when it predicted a booking, but it found only about 10% of completed bookings.
- SMOTE made almost no difference to XGBoost. It helped Random Forest a little in an earlier test (notebook 03), where recall went from 13% to 21%.
- Class weights worked much better. With smaller trees, the model found 75% of completed bookings and had the best F1 and ROC AUC, so I chose it.

### Final model results

Results on 5,000 test rows that were not used for training:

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

## How to run

The data comes from the British Airways Data Science simulation on [Forage](https://www.theforage.com). These files are in the `data` folder:

| File | What it is |
|---|---|
| `ba_summer_schedule.xlsx` | Flight schedule for Task 1 |
| `customer_booking.csv` | Customer booking data for Task 2 |
| `cleaned_customer_booking.csv` | Booking data with my new features, created by notebook 02 |
| `predicted_booking_customers.csv` | Test customers predicted to book, created by notebook 04 |

Install the packages (I used Python 3.12) and run the notebooks in order from the `notebooks` folder:

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook
```
