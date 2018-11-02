# ХХХ The page needs editing ХХХ

Method : **get**

Path : **/hookahMakersList**

Query parameters:

| Name        | Required           | Value           |
| :------------- |:-------------:|:-------------| 
| restaurantId     |N| string with restaurant identification, restaurantId from [restaurantsList request](https://github.com/istominaver/HookahsServer/wiki/restaurantsList-request) |
| city     |N| string with city name (Cyrillic) |

You can make request with one of the filters:
  1. hookahMastersId
  2. clientId

Request exemples:

1. Receive list of orders list by hookah master:

        http://<host>:<port>/hookahMakersList?hookahMastersId=0

Response:

2. Receive list of orders by client:

        http://<host>:<port>/ordersList?clientId=3

Responce:
  
  {  
    "action":"hookahMastersList",
    "result":"ok",
    "reqId":"1541140584450",
    "data":{  
      "ordersList":[  
         {  
            "clientName":"clientName",
            "orderId":"154065043",
            "condition":"processing",
            "hookahs":[  
               {  
                  "number":"1",
                  "mixId":"3"
               }
            ],
            "guestsNumber":"8",
            "placeId":"12",
            "time":"123",
            "restaurantId":"0",
            "clientId":"3",
            "payment":"false",
            "amount":"334",
            "hookahMastersId":"0",
            "phone":"0"
         },
         {  
            "clientName":"clientName",
            "orderId":"154065043",
            "condition":"finished",
            "hookahs":[  
               {  
                  "number":"1",
                  "mixId":"3"
               }
            ],
            "guestsNumber":"1",
            "placeId":"12",
            "time":"234",
            "restaurantId":"0",
            "clientId":"3",
            "payment":"false",
            "amount":"334",
            "hookahMastersId":"1",
            "phone":"0"
         }
      ],
      "clientId":"3"
    }
    }