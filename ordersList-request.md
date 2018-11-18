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
ordersList - list of orders objects, that contains next parameters:

| Name        | Required           | Value           |
| :------------- |:-------------:|:-------------| 
| amount     |Y| string with amount of order, received from [orderAmountCounting request](https://github.com/istominaver/HookahsServer/wiki/orderAmountCounting-request) |
| clientName     |Y| string with client name |
| peopleCount     |Y| string with number of people, who smoke |
| hookahMasterId     |Y| string with hookah master identifier, who makes hookah |
| hookahs     |Y| list of mixes objects, contains mixId and mixName from [hookahMenu request](https://github.com/istominaver/HookahsServer/wiki/hookahMenu-request) |
| phoneNumber     |Y| string with client phone number, who makes order |
| tableNumber     |Y| string with table number, where client sits |
| restaurantId     |Y| string with restaurant identification, restaurantId from [restaurantsList request](https://github.com/istominaver/HookahsServer/wiki/restaurantsList-request) |
| dueDate     |Y| string with date of order |
| condition     |Y| string with current condition of order |
| payment     |Y| string that identifies if payment was done |
| restaurantInfo     |Y| object with restaurantName and restaurantImageUrl |
| hookahMasterInfo     |Y| object with hookahMasterName and hookahMasterImageUrl |

Request exemples:

1. Receive list of orders list by hookah master:

        http://<host>:<port>/hookahMakersList?hookahMasterId=0

Response:

    {
    "action": "ordersList",
    "result": "ok",
    "reqId": "1542571953564",
    "data": {
        "ordersList": [
            {
                "clientName": "clientName",
                "phoneNumber": "0",
                "hookahMasterId": "0",
                "orderId": "1542571868538",
                "dueDate": "123",
                "condition": "new",
                "hookahs": [
                    {
                        "name": "Цитрусовый",
                        "mixId": "0"
                    }
                ],
                "hookahMasterInfo": {
                    "hookahMasterName": "Alex",
                    "hookahMasterImageUrl": "https://i.ytimg.com/vi/TmydKDeC_CY/maxresdefault.jpg"
                },
                "clientId": "3",
                "restaurantId": "1",
                "peopleCount": "9",
                "payment": "false",
                "amount": "334",
                "restaurantInfo": {
                    "restaurantName": "Голый шеф",
                    "restaurantImageUrl": "https://media-cdn.tripadvisor.com/media/photo-s/0b/49/4c/ec/caption.jpg"
                },
                "tableNumber": "12"
            }
        ],
        "clientId": "3"
    }
    }

2. Receive list of orders by client:

        http://<host>:<port>/ordersList?clientId=3

Responce:

    {
    "action": "ordersList",
    "result": "ok",
    "reqId": "1542571953564",
    "data": {
        "ordersList": [
            {
                "clientName": "clientName",
                "phoneNumber": "0",
                "hookahMasterId": "0",
                "orderId": "1542571868538",
                "dueDate": "123",
                "condition": "new",
                "hookahs": [
                    {
                        "name": "Цитрусовый",
                        "mixId": "0"
                    }
                ],
                "hookahMasterInfo": {
                    "hookahMasterName": "Alex",
                    "hookahMasterImageUrl": "https://i.ytimg.com/vi/TmydKDeC_CY/maxresdefault.jpg"
                },
                "clientId": "3",
                "restaurantId": "1",
                "peopleCount": "9",
                "payment": "false",
                "amount": "334",
                "restaurantInfo": {
                    "restaurantName": "Голый шеф",
                    "restaurantImageUrl": "https://media-cdn.tripadvisor.com/media/photo-s/0b/49/4c/ec/caption.jpg"
                },
                "tableNumber": "12"
            }
        ],
        "clientId": "3"
    }
    }
  
    