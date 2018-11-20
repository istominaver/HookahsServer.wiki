Method : **put**

Path : **/endWorkingDay**

Query parameters:

| Name        | Required           | Value           |
| :------------- |:-------------:|:-------------| 
| hookahMasterId     |Y| string with hookah master identifier, who makes hookah |

Request example:

    http://localhost:8081/endWorkingDay?hookahMasterId=1

Response example: 

    {
    "action": "startWorkingDay",
    "result": "ok",
    "reqId": "1542724393276",
    "data": {}
    }