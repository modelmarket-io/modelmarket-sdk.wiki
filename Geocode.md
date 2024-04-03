# Description

Provider: [ModelMarket](https://modelmarket.io)

## Input features
| Field name  | Type | Example | Description |
| ------------- | ------------- | ------------- | ------------- |
| address | string | Stortorget 9, 211 22 Malmö | Full address of the location for which coordinates are needed.

Certainly! Here's how you could describe the return structure of your API in markdown format, assuming we're documenting the response of a geocoding API:

## Return Structure

The API returns a JSON object containing the geocoded latitude and longitude of the provided address, along with the matched address from the geocoding service.

### Success Response

**HTTP Status Code**: `200 OK`

| Field name       | Type    | Example               | Description                                |
|------------------|---------|-----------------------|--------------------------------------------|
| latitude         | float   | 55.60587              | The latitude of the geocoded address.      |
| longitude        | float   | 13.00073              | The longitude of the geocoded address.     |
| matched_address  | string  | "Stortorget 9, 211 22 Malmö, Sweden" | The formatted address as returned by the geocoding service, which may slightly differ from the input address.

### Example JSON Response

```json
{
    "latitude": 55.60587,
    "longitude": 13.00073,
    "matched_address": "Stortorget 9, 211 22 Malmö, Sweden"
}
```

### Error Responses
The API may also return one of several error responses in case the address cannot be geocoded, no address is provided, or another error occurs.

#### Address Could Not Be Geocoded

**HTTP Status Code**: `400 Bad Request`

|  Example                             | Description                           |
|-------------------------------------|---------------------------------------|
| "Address could not be geocoded"     | Error message indicating that the provided address could not be geocoded.

```json
{"error": "Model error", "message": "{\"detail\":\"Address could not be geocoded\"}", "status": 400}
```


# Model Usage

## SDK

```python
import modelmarket as mm

mm_client = mm.Client()
# Login
mm_client.authenticate("USER","PASSWORD")

# Perform geocoding and get coordinates
coordinates = mm_client.models(input_features={
					  "address": "Stortorget 9, 211 22 Malmö"
				   }, 
				   provider="modelmarket",
				   model_name="geocode")


# Print the obtained coordinates
print("Latitude:", coordinates['latitude'])
print("Longitude:", coordinates['longitude'])
```

## Raw version
```bash
curl --location --request POST  'https://api.modelmarket.io/v1/models/normal/modelmarket/geocode' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <ACCESS_TOKEN>' \
--data-raw '{"address": "Stortorget 9, 211 22 Malmö"}'
```