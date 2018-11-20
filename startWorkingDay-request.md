Method : **put**

Path : **/startWorkingDay**

Query parameters:

| Name        | Required           | Value           |
| :------------- |:-------------:|:-------------| 
| hookahMasterId     |Y| string with hookah master identifier, who makes hookah |
| restaurantId     |Y| string with restaurant identification, restaurantId from [restaurantsList request](https://github.com/istominaver/HookahsServer/wiki/restaurantsList-request) |

Request example:

    http://localhost:8081/startWorkingDay?hookahMasterId=1&restaurantId=0

Response example: 

    {
    "action": "startWorkingDay",
    "result": "ok",
    "reqId": "1542724393276",
    "data": {}
    }