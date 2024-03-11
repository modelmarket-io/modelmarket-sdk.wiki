# Description

## Field list
| Field name  | Type | Example | Description |
| ------------- | ------------- | ------------- | ------------- |
| StructureType | string | 'house' | Building structure type of home. Accepted values are 'house', 'apartment', 'terraced_house', 'duplex', 'townhouse', 'vacation_house'
| OwnershipType | string | 'owned' | Ownership type of home. Accepted values are 'owned', 'co-operative', 'site_leasehold'
| LivingArea | int | 75 | Living area of home in square meters
| LotSizeArea | int | 1000 | Lot area in square meters
| SecondaryArea | int | 40 | Secondary area of home in square meters
| RoomsTotal | int | 4 | Number of rooms in home
| AssociationFee | int | 3500 | Monthly co-operation member fee
| YearBuilt | int | 1950 | Building construction year
| Latitude | decimal | 33.81209 | Latitude of current residence
| Longitude | decimal | -117.91896 | Longitude of current residence


# Model Usage

```python
import modelmarket as mm
import pandas as pd

mm_client = mm.Client()
# Login
mm_client.authenticate("USER","PASSWORD")


# Create a DataFrame
df = pd.DataFrame({
    "StructureType": ['house'],
    "OwnershipType": ['owned'],
    "LivingArea": [140],
    "LotSizeArea": [800],
    "SecondaryArea": [50],
    "RoomsTotal": [6],
    "AssociationFee": [None],
    "YearBuilt": [1930],
    "Longitude": [59.846345],
    "Latitude": [17.626405]
})


# Perform inference and get the predicted class
df['avm'] = mm_client.models(df, 
                 provider="realai", 
                 model_name="avm")


# Print the predicted probability of moving
print("Predicted Value of Home:", df['predictions'][:10])
```
