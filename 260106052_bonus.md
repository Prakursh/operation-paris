# Bonus Objective : Call the next meeting

## Part 1: Network meetings in the test period


Mission 3 identified ten scheduled meetings in La Defense at 03:00 (Paris local time), occurring every 48 hours from 2 to 20 February 2025. Taxi 9 met taxi 426 through 10 February and taxi 339 thereafter. Taxi 426 is absent from the test records, while taxi 339 continues to operate. The established schedule therefore predicts five meetings between 22 February and 2 March, involving taxis 9 and 339.

A meeting is confirmed under the task's definition when both taxis are recorded in the same zone and clock hour, and both have a longest stop of at least 10 minutes. When an observation is hidden by a test cut-off, the meeting is inferred rather than directly confirmed.

| Date (2025) | Hour | Zone | Taxi IDs | Status | Evidence |
|---|---|---|---|---|---|
| 22 February | 03:00 | La Defense | 9, 339 | Confirmed | Taxi 9 appears in the training data because its shift began before the train–test boundary. Both taxis are in La Defense; their longest stops are 32.5 and 36.1 min, with idle times of 56.3 and 57.3 min respectively. Taxi 339's test row ID is 27166. |
| 24 February | 03:00 | La Defense | 9, 339 | Confirmed | Test rows 29348 and 28495 show longest stops of 20.2 and 20.5 min, idle times of 57.8 and 58.0 min, and distances of 0.79 and 0.30 km respectively. |
| 26 February | 03:00 | La Defense | 9, 339 | Confirmed | Test rows 27403 and 31525 show longest stops of 23.2 and 22.1 min, idle times of 58.2 and 56.1 min, and distances of 0.75 and 0.84 km respectively. |
| 28 February | 03:00 | La Defense | 9, 339 | Inferred | Taxi 9 is observed in row 26893 with a 28.6-minute longest stop, 58.1 idle minutes and 0.99 km driven. Taxi 339's visible shift ends at 01:00 (row 26679), before the scheduled meeting. The uninterrupted 48-hour pattern supports the inference, but taxi 339's meeting observation is hidden. |
| 2 March | 03:00 | La Defense | 9, 339 | Inferred | Taxi 339 is observed in row 28576 with a 22.4-minute longest stop, 54.6 idle minutes and 0.61 km driven. Taxi 9's visible shift ends at 02:00 (row 29581). The established schedule and taxi 339's behaviour support the inference, but taxi 9's meeting observation is hidden. |

In total, there are **three directly confirmed and two strongly inferred meetings**. Every one of the seven available test-side observations at the expected meeting hour records less than 1 km of driving, reinforcing the pattern of extended waiting. The two inferred meetings are not presented as directly observed facts.

## Part 2: Prediction rows immediately preceding a meeting

The qualifying criterion is a test row marked `to_predict = 1` belonging to a participating taxi exactly one hour before the expected meeting. There is one qualifying row:

| row_id | taxi_id | Observation timestamp | Expected meeting timestamp | Predicted next_hour_km (km) |
|---|---:|---|---|---:|
| 29581 | 9 | 2025-03-02 02:00 | 2025-03-02 03:00 | 16.670321 |

**Explanation:** This is the prediction in the submitted ensemble (60% tuned absolute-error gradient boosting, 20% XGBoost and 20% median regression). Taxi 9 had driven 29.19 km and recorded 17.2 idle minutes in the current hour. The model uses general driving predictors and historical features, but does not explicitly encode network membership or the recurring meeting schedule. Although the network evidence suggests that the next-hour distance could be much smaller, the true distance is hidden; the submitted prediction has not been altered. This illustrates a limitation of the general-purpose model when predicting rare, scheduled anomalies.

Rows 27166, 26893 and 28576 are at 03:00 itself, not the preceding hour. Row 26679 is at 01:00, two hours before the expected meeting, and therefore does not qualify.
