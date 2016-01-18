Welcome to the introsde-businessLogic wiki!

# Business Logic Layer

This layer receives requests from the UI layer and it gets data from the storage layer and processes it to send results back. It is responsible for checking if the goals are hit by the user and for getting the details from the storage (database).

## Endpoints

### GET/businessLogic/getPersonDetails

https://limitless-chamber-1231.herokuapp.com/introsde/businessLogic/getPersonDetails

**Description**

Getting person's details

**Content type**

APPLICATION_JSON

**Success response**

Code 200

**Error response**

Code 204

**Response example**

`{"name":"Anastasiia","birthdate":"1986/05/21","lastname":"Karpenko","lifeStatus":[{"measure":"weight","value":"68"},{"measure":"height","value":"1.74"},{"measure":"steps","value":"3000"},{"measure":"water","value":"8"}],"idPerson":1}`


### GET/businessLogic/getGoals

https://limitless-chamber-1231.herokuapp.com/introsde/businessLogic/getGoals

**Description**

Getting person's goals

**Content type**

APPLICATION_JSON

**Success response**

Code 200

**Error response**

Code 204

**Response example**

`[{"value":3000,"type":"steps","idGoal":1},{"value":3,"type":"water","idGoal":2}]`



### GET/businessLogic/compare/{measure}

https://limitless-chamber-1231.herokuapp.com/introsde/businessLogic/compare/steps
https://limitless-chamber-1231.herokuapp.com/introsde/businessLogic/compare/water

**Description**

Comparing the goals and life status measures to see if the goal is hit. The following measures can be compared with goals: steps and water.

**Content type**

APPLICATION_JSON

**Success response**

Code 200

**Error response**

Code 204

**Response example**

`{"comparisonInfo": {`
    `"result": "ok",`
    `"measure": "steps",`
    `"goalValue": 3000,`
    `"lifeStatusValue": 3000`
`}}`