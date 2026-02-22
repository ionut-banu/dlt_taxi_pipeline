# dlt_taxi_pipeline
Workshop 1: Ingestion with dlt

### Question 1. What is the start date and end date of the dataset?
2009-06-01 to 2009-07-01
```sql
SELECT MIN(trip_pickup_date_time),
    MAX(trip_pickup_date_time),
    MIN(trip_dropoff_date_time),
    MAX(trip_dropoff_date_time) 
FROM "taxi_pipeline"."taxi_pipeline_dataset_20260219083137"."taxis"
```
![Start and end date](start_and_end_date.png)

### Question 2. What proportion of trips are paid with credit card?
26.66%
```sql
SELECT SUM(CASE WHEN payment_type = 'Credit' THEN 1 ELSE 0 END) AS credit,
    COUNT(*) AS all,
    SUM(CASE WHEN payment_type = 'Credit' THEN 1 ELSE 0 END) / COUNT(*) AS percentage
FROM "taxi_pipeline"."taxi_pipeline_dataset_20260219083137"."taxis"
```
![Credit percentage](credit_percentage.png)

### Question 3. What is the total amount of money generated in tips?
$6,063.41
```sql
SELECT SUM(tip_amt)
FROM "taxi_pipeline"."taxi_pipeline_dataset_20260219083137"."taxis"
```
![Total tip amount](total_tip_amount.png)