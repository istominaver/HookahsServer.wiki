Method : **post**

Path : **/clientAuth**

Request body parameters:

| Name        | Required           | Value           |
| :------------- |:-------------:|:-------------| 
| phone     |Y| string with client phone number (format??) |
| name     |Y| string with client name |
| password     |Y| string with client password (restrictions????)|

Successful response parameters:

| Name        | Required           | Value           |
| :------------- |:-------------:|:-------------| 
| clientId     |Y| generated client id |
| state     |Y| string with state of client, can be 2 variants: "needPhoneConfirmation" - for new, unverified client, "authorized" - successfully authorized client|

Possible responses with errors:


Request body example:

    {
	"phone":"380504511016",
	"name":"Nika",
	"password":"tes0t2"
    }

Successful response example: 

    {
    "action": "clientAuth",
    "result": "ok",
    "reqId": "1544128806138",
    "data": {
        "clientId": "1544128805678",
        "state": "needPhoneConfirmation"
    }
    }

Errors response exemple: