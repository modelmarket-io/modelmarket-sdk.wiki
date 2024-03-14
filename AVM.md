# Description

## Field list
| Field name  | Type | Example | Description |
| ------------- | ------------- | ------------- | ------------- |
| property_sub_type | string | 'SingleFamilyResidence' | Building structure type of home. Accepted values are 'SingleFamilyResidence', 'Apartment', 'Townhouse', 'Duplex', 'Terraced', 'Cabin', 'Farm'
| occupant_type | string | 'Owner' | Ownership type of home. Accepted values are 'Owner', 'TenantOwnership', 'Lease'
| living_area | int | 75 | Living area of home in square meters
| lot_size_area | int | 1000 | Lot area in square meters
| secondary_area | int | 40 | Secondary area of home in square meters
| rooms_total | int | 4 | Number of rooms in home
| association_fee | int | 3500 | Monthly co-operation member fee
| year_built | int | 1950 | Building construction year
| latitude | decimal | 33.81209 | Latitude of current residence
| longitude | decimal | -117.91896 | Longitude of current residence


# Model Usage

```python
import modelmarket as mm
import pandas as pd

mm_client = mm.Client()
# Login
mm_client.authenticate("USER","PASSWORD")


# Create a DataFrame
df = pd.DataFrame({
    "property_sub_type": ['SingleFamilyResidence'],
    "occupant_type": ['Owner'],
    "living_area": [140],
    "lot_size_area": [800],
    "secondary_area": [50],
    "rooms_total": [6],
    "association_fee": [None],
    "year_built": [1930],
    "longitude": [59.846345],
    "latitude": [17.626405]
})


# Perform inference and get the predicted class
import modelmarket as mm
import pandas as pd

mm_client = mm.Client()
# Login
mm_client.authenticate("USER","PASSWORD")

# Perform inference and get the predicted value
df['avm'] = mm_client.models(df, 
                 provider="realai", 
                 model_name="avm")


# Print the predicted probability of moving
print("Predicted Value of Home:", df['predictions'][:10])
```

## Raw version
```bash
curl --location 'https://api.modelmarket.io/v1/models/normal/realai/avm' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <ACCESS_TOKEN>' \
--data '{"property_sub_type":"SingleFamilyResidence",
      "living_area":150.0,
      "lot_size_area":32,
      "secondary_area":null,
      "rooms_total":3,
      "purchase_contract_date":"2022-04-01",
      "latitude":59.405589084302875,
      "longitude":18.32353631202982,
      "occupant_type":"Owner",
      "association_fee":null,
      "year_built":1992}'

```
