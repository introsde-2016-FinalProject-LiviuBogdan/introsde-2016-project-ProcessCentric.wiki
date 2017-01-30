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

**POST /profile**
 
_Description: saves the Person input in the database and returns it (includes healthprofile)  _

_Request body:_
```
{ 
    "firstname": "Jimmy Jr.",
    "lastname": "Hendrix",
    "birthdate": -788922000000,
    "email": "j.hendrix@gmail.com",
    "username": "j.hendrix",
    "currentHealth": { 
       "measure": [{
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
_Response Body Example:_
```
{ 
    "personId": 5,
    "firstname": "Jimmy Jr.",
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

**GET /profile/{id}**
 
_Description: returns a Person containing all profile information _

_Response body:_
```
{ 
    "personId": 5,
    "firstname": "Jimmy Jr.",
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

**PUT /profile/{id}**
 
_Description: updates person specified information (cannot change healthprofile) _

_Request body ({id} = 5):_
```
{ 
    "firstname": "John",
    "email": "john.hendrix@gmail.com",
    "username": "john.hendrix"
}
```

_Response body:_
```
{ 
    "personId": 5,
    "firstname": "John Jr.",
    "lastname": "Hendrix",
    "birthdate": -788922000000,
    "email": "john.hendrix@gmail.com",
    "username": "john.hendrix",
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

**GET /profile/{id}/goals**
 
_Description: returns a List<Goal> containing all the Goals of person with id = {id} _

_Response body:_
```
[
  {
    "gid": 154,
    "value": "1500",
    "measureDefinition": {
      "measureType": "calories",
      "measureValueType": "double"
    }
  },
  {
    "gid": 155,
    "value": "8",
    "measureDefinition": {
      "measureType": "sleep",
      "measureValueType": "double"
    }
  }
]
```
**POST /profile/{id}/goals**
 
_Description: creates a given Goal in the database and returns it _

_Request body:_
```
{
    "value": "75",
    "measureDefinition": {
      "measureType": "weight",
      "measureValueType": "double"
    }
}
```

_Response body:_
```
{
  "gid": 156,
  "value": "75",
  "measureDefinition": {
    "measureType": "weight",
    "measureValueType": "double"
  }
}
```

**GET /profile/{id}/goals/{gid}**
 
_Description: retrieve the Goal with gid = {gid} from person with id = {id} _

_Response body:_
```
{
  "gid": 156,
  "value": "75",
  "measureDefinition": {
    "measureType": "weight",
    "measureValueType": "double"
  }
}
```

**GET /profile/{id}/achievements**
 
_Description: returns a List<Achievement> containing all the Achievements of person with id = {id} _

_Response body:_
```
[
  {
    "achievementId": 1,
    "value": "60",
    "completed": 1480374000000,
    "measureDefinition": {
      "measureType": "weight",
      "measureValueType": "double"
    }
  }
]
```

**GET /profile/{id}/achievements/{idAchievement}**
 
_Description: retrieve the Achievement with achievementId = {idAchievement} from person with id = {id} _

_Response body:_
```
{
   "achievementId": 1,
   "value": "60",
   "completed": 1480374000000,
   "measureDefinition": {
     "measureType": "weight",
     "measureValueType": "double"
   }
}
```

**GET /profile/{id}/history/{measureType}**
 
_Description: returns a List<HealthMeasureHistory> containing all the measures of person with id = {id} _

_Response body for GET /profile/3/history/height:_
```
[
  {
    "mid": 204,
    "measureValue": "1.7",
    "dateRegistered": 1480460400000,
    "measureDefinition": {
      "measureType": "height",
      "measureValueType": "double"
    }
  },
  {
    "mid": 1185,
    "measureValue": "1.80",
    "dateRegistered": 1480374000000,
    "measureDefinition": {
      "measureType": "height",
      "measureValueType": "double"
    }
  }
]
```
**POST /profile/{id}/history/{measureType}**
 
_Description: creates a new measure for person with id ={id} in the database and returns Feedback containing message and picture link _

_Request body:_
```
{
    "measureValue": "75",
    "measureDefinition": {
      "measureType": "weight",
      "measureValueType": "double"
    }
}
```

_Response body (if previous goal was set):_
```
{
  "message": "You have completed your goal weight --> 75! \n Congratulations!",
  "link": "https://pixabay.com/get/e83cb4062af01c2ad65a5854e24f4e91e67fe2c818b5194492f7c27ca3e4_640.jpg"
}
```
**GET /measureTypes**
 
_Description: returns List<String> of accepted measure types_

_Response body:_
```
[
  "weight",
  "height",
  "bloodpressure",
  "heartrate",
  "bmi",
  "calories",
  "sleep"
]
```
