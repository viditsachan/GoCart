# Appendix — Code & SQL snippets

## Key Python snippets (from notebooks/02_cleaning_final.ipynb)

### Column rename

```python
# set final column names
# (keeps order consistent and fixes naming issues)
df.columns = [
    'date', 'time', 'booking_id', 'booking_status', 'customer_id',
    'vehicle_type', 'pickup_location', 'drop_location',
    'avg_vtat', 'avg_ctat',
    'cancelled_by_customer', 'cancel_reason_customer',
    'cancelled_by_driver', 'cancel_reason_driver',
    'incomplete_ride', 'incomplete_reason',
    'booking_value', 'payment_method',
    'ride_distance', 'driver_rating', 'customer_rating'
]
```

### Parse date/time and derive features

```python
df['date'] = pd.to_datetime(df['date'], format='%d/%m/%Y')
df['hour'] = pd.to_datetime(df['time'], format='%H:%M:%S').dt.hour

def time_bucket(hour):
    if 5 <= hour < 9:    return 'Early Morning'
    elif 9 <= hour < 12: return 'Morning'
    elif 12 <= hour < 16: return 'Afternoon'
    elif 16 <= hour < 20: return 'Evening'
    elif 20 <= hour < 24: return 'Night'
    else:                 return 'Late Night'

df['time_of_day'] = df['hour'].apply(time_bucket)
```

### Cleaning and null handling

```python
# strip whitespace
for col in ['booking_status','vehicle_type','pickup_location','drop_location',
            'payment_method','cancel_reason_customer','cancel_reason_driver','incomplete_reason']:
    df[col] = df[col].str.strip()

# fill reason nulls
for col in ['cancel_reason_customer','cancel_reason_driver','incomplete_reason']:
    df[col] = df[col].fillna('Not Applicable')
```

### Dtype fixes & duplicates

```python
# flags to int
df[['cancelled_by_customer','cancelled_by_driver','incomplete_ride']] = 
    df[['cancelled_by_customer','cancelled_by_driver','incomplete_ride']].astype(int)

# drop duplicate booking_id
df = df.drop_duplicates(subset='booking_id', keep='first')
```

### Derived columns & revenue loss estimate

```python
# success/cancel flags and cancellation party
(df['is_successful'] == (df['booking_status'] == 'Success').astype(int))

# revenue lost: use overall avg booking_value as a simple proxy for each non-successful ride
avg_fare = df['booking_value'].mean()
df['revenue_lost'] = df.apply(lambda r: round(avg_fare, 2) if r['is_successful'] == 0 else 0, axis=1)

# pickup area numeric extraction
df['pickup_area_num'] = df['pickup_location'].str.extract(r'(\d+)').astype(float)
```

## SQL logic excerpts (if using derived table loads)

Example aggregation used in `05_final_load_prep.ipynb` style (pseudocode):

```sql
-- total revenue lost and cancellation rates by pickup area
SELECT pickup_area_num,
       COUNT(*) AS total_rides,
       SUM(CASE WHEN is_cancelled = 1 THEN 1 ELSE 0 END) AS cancelled_rides,
       AVG(avg_vtat) AS avg_vtat_minutes,
       AVG(avg_ctat) AS avg_ctat_minutes,
       SUM(revenue_lost) AS revenue_lost_total
FROM ola_bengaluru_cleaned
GROUP BY pickup_area_num
ORDER BY revenue_lost_total DESC;
```

(Adapt SQL to your warehouse dialect; this is generic ANSI-style SQL.)
