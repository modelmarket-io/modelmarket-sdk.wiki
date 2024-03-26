# Description

Provider: [ModelMarket](https://modelmarket.io)

## Input features
| Field name  | Type | Example | Description |
| ------------- | ------------- | ------------- | ------------- |
| address | string | 'Stortorget 9, 211 22 Malmö, Sweden' | Full address of the location for which coordinates are needed.

# Model Usage

## SDK

```python
import modelmarket as mm

mm_client = mm.Client()
# Login
mm_client.authenticate("USER","PASSWORD")

# Perform geocoding and get coordinates
coordinates = mm_client.models(input_features={
					  "address": "Stortorget 9, 211 22 Malmö, Sweden"
				   }, 
				   provider="ModelMarket",
				   model_name="geocoder")


# Print the obtained coordinates
print("Latitude:", coordinates['latitude'])
print("Longitude:", coordinates['longitude'])
```

## Raw version
```bash
curl --location --request POST  'https://api.modelmarket.io/v1/models/geocoder/modelmarket' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <ACCESS_TOKEN>' \
--data-raw '{"address": "Stortorget 9, 211 22 Malmö, Sweden"}'
```