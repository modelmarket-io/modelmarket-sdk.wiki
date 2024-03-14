# Quick start

## Access token

### SDK
```python
import modelmarket as mm
import pandas as pd

mm_client = mm.Client()
# Login
mm_client.authenticate("USER","PASSWORD")
print(mm_client.access_token)
```


### Raw
```bash
curl --location 'https://api.modelmarket.io/oauth/token' \
--header 'Content-Type: application/json' \
--data '{"username":<USERNAME>,
"password":<PASSWORD>}'
```
