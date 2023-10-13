# Description

## Field list
| Field name  | Type | Example | Description |
| ------------- | ------------- | ------------- | ------------- |
| income | int | 450000 | Yearly gross income
| capital_income | int | 50000 | Yealy capital income
| working_years | int | 10 | Number of years with employment income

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
