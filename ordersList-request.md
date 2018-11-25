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
    "reqId": "1543177545311",
    "data": {
        "ordersList": [
            {
                "clientName": "clientName",
                "phoneNumber": "0",
                "hookahMasterName": "Alex",
                "hookahMasterId": "0",
                "orderId": "1543177090775",
                "dueDate": "123",
                "restaurantImageURL": "https://objor.com/uploads/posts/2018-2/8485-1-5a7dcb4e6b7ad.jpeg",
                "condition": "new",
                "hookahs": [
                    {
                        "filling": "water",
                        "hookahBowl": "clay",
                        "strength": "middle",
                        "mixId": "0",
                        "price": 222,
                        "imageURL": "https://infohookah.ru/wp-content/uploads/2017/12/680035-citrus-8fcd7.jpg",
                        "name": "Цитрусовый",
                        "tabacco": [
                            {
                                "brand": "Serbetli",
                                "sort": "Грейпфрут"
                            },
                            {
                                "brand": "Serbetli",
                                "sort": "Лимон"
                            },
                            {
                                "brand": "Afzal",
                                "sort": "Апельсин"
                            }
                        ],
                        "description": "Нужно взбодриться, проснуться или зарядиться энергией для новых свершений? Аромат лимона, апельсина и грейпфрута непременно пробудит активность и поднимет настроение.",
                        "categoryId": "sour",
                        "likes": 17
                    }
                ],
                "clientId": "3",
                "restaurantId": "1",
                "restaurantName": "Кальян Бар Терки",
                "peopleCount": "9",
                "payment": "false",
                "amount": "334",
                "hookahMasterImageURL": "http://s1.fotokto.ru/photo/full/325/3255436.jpg",
                "tableNumber": "12"
            }
        ],
        "hookahMasterId": "0"
    }
    }

2. Receive list of orders by client:

        http://<host>:<port>/ordersList?clientId=3

Responce:

     { 
     "action": "ordersList",
     "result": "ok",
     "reqId": "1543177391846",
     "data": {
        "ordersList": [
            {
                "clientName": "clientName",
                "phoneNumber": "0",
                "hookahMasterName": "Alex",
                "hookahMasterId": "0",
                "orderId": "1543177090775",
                "dueDate": "123",
                "restaurantImageURL": "https://objor.com/uploads/posts/2018-2/8485-1-5a7dcb4e6b7ad.jpeg",
                "condition": "new",
                "hookahs": [
                    {
                        "filling": "water",
                        "hookahBowl": "clay",
                        "strength": "middle",
                        "mixId": "0",
                        "price": 222,
                        "imageURL": "https://infohookah.ru/wp-content/uploads/2017/12/680035-citrus-8fcd7.jpg",
                        "name": "Цитрусовый",
                        "tabacco": [
                            {
                                "brand": "Serbetli",
                                "sort": "Грейпфрут"
                            },
                            {
                                "brand": "Serbetli",
                                "sort": "Лимон"
                            },
                            {
                                "brand": "Afzal",
                                "sort": "Апельсин"
                            }
                        ],
                        "description": "Нужно взбодриться, проснуться или зарядиться энергией для новых свершений? Аромат лимона, апельсина и грейпфрута непременно пробудит активность и поднимет настроение.",
                        "categoryId": "sour",
                        "likes": 17
                    }
                ],
                "clientId": "3",
                "restaurantId": "1",
                "restaurantName": "Кальян Бар Терки",
                "peopleCount": "9",
                "payment": "false",
                "amount": "334",
                "hookahMasterImageURL": "http://s1.fotokto.ru/photo/full/325/3255436.jpg",
                "tableNumber": "12"
            }
        ],
        "clientId": "3"
    }
    }
  
    