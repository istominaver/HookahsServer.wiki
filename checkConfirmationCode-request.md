Method : **post**

Path : **/checkConfirmationCode**

Request body parameters:

| Name        | Required           | Value           |
| :------------- |:-------------:|:-------------| 
| phone     |Y| string with client phone number (format??) |
| confirmationCode     |Y| 6 digit number, generated in [clientAuth request](https://github.com/istominaver/HookahsServer/wiki/clientAuth-request) |

Response parameters:

| Name        | Required           | Value           |
| :------------- |:-------------:|:-------------| 
| clientId     |Y| client identifier generated in [clientAuth request](https://github.com/istominaver/HookahsServer/wiki/clientAuth-request) | |
| state     |Y| string with state of client, will be "_authorized_", that means successfully authorized client|

Request body example:

    {
    "phone":"380504511016",
    "confirmationCode":"650934"
    }

Response example: 

    {
    "action": "checkConfirmationCode",
    "result": "ok",
    "reqId": "1544133751785",
    "data": {
        "clientId": "1544133718526",
        "state": "authorized"
    }
    }

Possible response with errors: