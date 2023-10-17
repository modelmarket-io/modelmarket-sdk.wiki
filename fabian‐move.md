# Description

## Field list
| Field name  | Type | Example | Description |
| ------------- | ------------- | ------------- | ------------- |
| income | int | 450000 | Yearly gross income
| capital_income | int | 50000 | Yealy capital income
| working_years | int | 10 | Number of years with employment income
| parent_income | int | 650000 | Yearly gross income of parents
| live_with_parents | binary | 1 | Binary indicator, 1 = live in parental home, 0 otherwise
| ownership_type | string | 'rental' | Ownership type of current home. Options are 'owned', 'coop', 'rental'.
| working_years | int | 5 | Number of years with labor income
| age | int | 25 | Age of individual in full years
| latitude | decimal | 33.81209 | Latitude of current residence
| longitude | decimal | -117.91896 | Longitude of current residence
| kids_0_3 | int | 2 | Number of kids in household ages 0-3 years
| kids_4_6 | int | 1 | Number of kids in household ages 4-6 years
| kids_7_10 | int | 0 | Number of kids in household ages 7-10 years
| kids_11_15 | int | 0 | Number of kids in household ages 11-15 years
| kids_16_17 | int | 0 | Number of kids in household ages 16-17 years
| kids_18_plus | int | 1 | Number of kids in household ages 18+ years
| household_size | int | 5 | Number individuals in household


# Model Usage

```python
import modelmarket as mm
import pandas as pd

mm_client = mm.Client()
# Login
mm_client.authenticate("USER","PASSWORD")


nr_obs = 10000
# Create a DataFrame
df = pd.DataFrame({
    "inc": [1.1 + i * 0.01 for i in range(nr_obs)],
    "faminc": [1.1 + i * 0.01 for i in range(nr_obs)],
    "capinc": [1.1 + i * 0.01 for i in range(nr_obs)],
    "age": [30 + i for i in range(nr_obs)],
    "inc_par": [0.9 for i in range(nr_obs)],
    "price_par": [0.8 for i in range(nr_obs)],
    "worky": [0.7 for i in range(nr_obs)],
    "mfrent": [0.6 for i in range(nr_obs)],
    "mfbrf": [0.5 for i in range(nr_obs)]
})


# Perform inference and get the predicted class
df['move'] = mm_client.models(df, 
                 provider="fabian", 
                 model_name="move")


# Print the predicted probability of moving
print("Predicted Probability of Moving:", df['move'][:10])
```
