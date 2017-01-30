#Welcome to the introsde-2016-project-ProcessCentric wiki!

## Heroku Link: https://virtual-lifecoach-pc.herokuapp.com/gateway

### Process Centric Service
All requests from and replies to the client user interface go through this layer.

### REST requests
This documentation shows interaction using _application/json_ input/output.

**GET /profile**
 
_Description: returns a List<Person> containing all the Person entries in the database _

_Response body:_
```
[
  {
    "personId": 3,
    "firstname": "Jane",
    "lastname": "Metal",
    "birthdate": -788922000000,
    "email": "jj.norris@gmail.com",
    "username": "jj.norris",
    "currentHealth": {
      "measure": [
        {
          "mid": 1185,
          "measureValue": "1.80",
          "dateRegistered": 1480374000000,
          "measureDefinition": {
            "measureType": "height",
            "measureValueType": "double"
        }}]}},
 { "personId": 4,
    "firstname": "Jimmy",
    "lastname": "Hendrix",
    "birthdate": -788922000000,
    "email": "j.hendrix@gmail.com",
    "username": "j.hendrix",
    "currentHealth": {}
}]
```

**GET /profile/{id}**
 
_Description: returns a Person containing all profile information _

_Response body:_
```
 { "personId": 4,
    "firstname": "Jimmy",
    "lastname": "Hendrix",
    "birthdate": -788922000000,
    "email": "j.hendrix@gmail.com",
    "username": "j.hendrix",
    "currentHealth": { 
       "measure": [{
          "mid": 1185,
          "measureValue": "1.80",
          "dateRegistered": 1480374000000,
          "measureDefinition": {
            "measureType": "height",
            "measureValueType": "double"
           }
        }]
    }
}
```


