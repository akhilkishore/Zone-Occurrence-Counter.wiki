Welcome to the Zone-Occurrence-Counter wiki!
## Zone counts API

Get the count of each zone present in the input CSV

**URL** : `/count-zone-occurrence`

**Method** : `POST`

### Success Response

```json
  {
	"status": true,
	"message": "Success",
        "data": {
            "123ZONE456": 2,
            "124XYZ1234": 1,
            "8CAB2": 2,
            "9SPECIAL12": 1
        }
  }
```
### Error Response

```json
  {
	"status": false,
	"message": "Invalid Request",
        "data": {
        }
  }
```

***

