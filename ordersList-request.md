Method : **get**

Path : **/ordersList**

Query parameters:

| Name        | Required           | Value           |
| :------------- |:-------------:|:-------------| 
| hookahMasterId     |N| string with hookah master identification, who works on order |
| clientId     |N| string with client identification |

You should make request with one of the parameters:
  1. hookahMasterId
  2. clientId

**Response parameters** : see core parameters on [Home page](https://github.com/istominaver/HookahsServer/wiki).

**Response data**:
ordersList - list of orders objects, that consist next parameters:



Request exemples:

1. Receive list of orders list by hookah master:

        http://<host>:<port>/hookahMakersList?hookahMasterId=0

Response:

{
    "action":"hookahMastersList",
    "result":"ok",
    "reqId":"1541363078697",
    "data":{
      "ordersList":[
         {
            "clientName":"clientName",
            "phoneNumber":"0",
            "hookahMasterId":"0",
            "orderId":"1541360844276",
            "dueDate":"123",
            "condition":"new",
            "hookahs":[
               {
                  "mixId":"0"
               }
            ],
            "clientId":"3",
            "restaurantId":"0",
            "peopleCount":"9",
            "payment":"false",
            "amount":"334",
            "tableNumber":"12"
         }
      ],
      "hookahMasterId":"0"
    }
    }

2. Receive list of orders by client:

        http://<host>:<port>/ordersList?clientId=3

Responce:

    {
    "action":"hookahMastersList",
    "result":"ok",
    "reqId":"1541363164738",
    "data":{
      "ordersList":[
         {
            "clientName":"clientName",
            "phoneNumber":"0",
            "hookahMasterId":"0",
            "orderId":"1541360844276",
            "dueDate":"123",
            "condition":"new",
            "hookahs":[
               {
                  "mixId":"0"
               }
            ],
            "clientId":"3",
            "restaurantId":"0",
            "peopleCount":"9",
            "payment":"false",
            "amount":"334",
            "tableNumber":"12"
         }
      ],
      "clientId":"3"
    }
    }
  
    