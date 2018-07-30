## Background information
For background information on the write API, see the [read API documentation](https://github.com/akvo/akvo-rsr/wiki/RSR_Partner-API-Read). In works in a similar manner.

## Methods
The following methods are allowed:
- ```GET``` (see read API)
- ```POST``` for adding a new object to the database
- ```PUT``` for updating all fields of an existing object
- ```PATCH``` for updating a subset of the fields of an existing object
- ```DELETE``` for deleting an object

## Access
Since not every API user should be able to just add, update or delete any object, we work with object level permissions based on the user's organisation and role. Please consult with the Akvo staff to see what level of access is needed for your account.

### Example

Below is an example of a `POST` request to the API - it posts an indicator
period update. This code uses Python and the `requests` library, but you can use
a tool of your choice for doing this.

```python
import json
import requests

URL = 'http://rsr.akvo.org/rest/v1/indicator_period_data_framework/?format=json&limit=100'
API_KEY = '<API_KEY>'

headers = {
    'content-type': 'application/json',
    'Authorization': 'Token {}'.format(API_KEY)
}
data = {
    "id": "new-1",
    "period": 6530,
    "user": 25213,
    "value": "12",
    "narrative": "",
    "text": "",
    "status": "D",
    "actual_value": 14,
    "disaggregations": []
}

r = requests.post(URL, data=json.dumps(data), headers=headers)
print(r.status_code)
```

## API code of conduct
When using the Akvo RSR API, please respect our API Code of Conduct:
<http://www.akvo.org/web/akvo-rsr-api-code-of-conduct>.
