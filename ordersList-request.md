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

| Name        | Required           | Value           |
| :------------- |:-------------:|:-------------| 
| amount     |Y| string with amount of order, received from [orderAmountCounting request](https://github.com/istominaver/HookahsServer/wiki/orderAmountCounting-request) |
| clientName     |Y| string with client name |
| peopleCount     |Y| string with number of people, who smoke |
| hookahMasterId     |Y| string with hookah master identifier, who makes hookah |
| hookahs     |Y| list of hookahs info, received from [hookahMenu request](https://github.com/istominaver/HookahsServer/wiki/hookahMenu-request) |
| phoneNumber     |Y| string with client phone number, who makes order |
| tableNumber     |Y| string with table number, where client sits |
| restaurantId     |Y| string with restaurant identification, restaurantId from [restaurantsList request](https://github.com/istominaver/HookahsServer/wiki/restaurantsList-request) |
| dueDate     |Y| string with date of order |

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
  
    