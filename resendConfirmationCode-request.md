post
/resendConfirmationCode

request : 

    { "phone":"380504511076" }

success :

    {
    "action": "resendConfirmationCode",
    "result": "ok",
    "reqId": "1545122351097",
    "data": {
        "clientId": "1544980303654"
    }
    }

errors :

    {"errorType":"software","errorCode":"verifiedPhoneNumber","errorText":'Номер телефона уже подтвержден.'});}
    {"errorType":"software","errorCode":"unauthorizedUser","errorText":'Неавторизованный пользователь.'});} 
    {"errorType":"software","errorCode":"resendConfirmationCodeExceeded","errorText":'Превышено число запросов на повтоную отправку кода подтверждения.'});}

