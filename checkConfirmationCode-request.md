Method : **post**

Path : **/checkConfirmationCode**

Request body parameters:

| Name        | Required           | Value           |
| :------------- |:-------------:|:-------------| 
| phone     |Y| string with client phone number (format??) |
| confirmationCode     |Y| 6 digit number, generated in [clientAuth request] (https://github.com/istominaver/HookahsServer/wiki/clientAuth-request) |

Response parameters:

| Name        | Required           | Value           |
| :------------- |:-------------:|:-------------| 
| clientId     |Y| generated client id |
| state     |Y| string with state of client, can be 2 variants: "_needPhoneConfirmation_" - for new, unverified client; "_authorized_" - successfully authorized client|

Request body example:

    {
	"phone":"380504511016",
	"name":"Nika",
	"password":"tes0t2"
    }

Response example: 

    {
    "action": "clientAuth",
    "result": "ok",
    "reqId": "1544128806138",
    "data": {
        "clientId": "1544128805678",
        "state": "needPhoneConfirmation"
    }
    }
