Method : **post**

Path : **/checkConfirmationCode**

Request body parameters:

| Name        | Required           | Value           |
| :------------- |:-------------:|:-------------| 
| phone     |Y| string with client phone number (12 digits without any other characters, only Ukrainian numbers are accepted) |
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
 - successful response example:

        {
        "action": "checkConfirmationCode",
        "result": "ok",
        "reqId": "1544133751785",
        "data": {
            "clientId": "1544133718526",
            "state": "authorized"
        }
        }

- response example with error:

        {
        "action": "checkConfirmationCode",
        "result": "error",
        "reqId": "1544208358207",
        "error": {
            "errorType": "consumer",
            "errorCode": "confirmationCodeInputError",
            "errorText": "Неверный код подтверждения, попробуйте снова."
        }
        }

Possible consumer errors:

| errorCode        | errorText           | Following action           |
| :-------------: |:-------------|:-------------| 
| confirmationCodeInputError     |Неверный код подтверждения, попробуйте снова.| Client should enter the code again |
| enterConfirmationCodeTimeout| Срок действия временного кода истек.| Client should be redirected on authorization|
| confirmationCodeInputLimit| Вы превысили допустимое количество попыток ввода кода подтверждения.| Client should be redirected on authorization|
| alreadyСonfirmed| Телефон подтвержден ранее, необходимо пройти авторизацию.| Client should be redirected on authorization|
