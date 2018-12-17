    body
    {
    "hookahMasterId": "0",
    "categoryId": "sour",
    "description": "Нужно взбодриться, проснуться или зарядиться энергией для новых свершений? Аромат лимона, апельсина и грейпфрута непременно пробудит активность и поднимет настроение.",
    "filling": "water",
    "hookahBowl": "clay",
    "restaurantId": "1",
    "imageURL": "https://infohookah.ru/wp-content/uploads/2017/12/680035-citrus-8fcd7.jpg",
    "mixId": "0",
    "name": "Цитрусовый",
    "price": 222,
    "strength": "middle",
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
    }]
    }

    response
    {
    "action": "hookahMix",
    "result": "ok",
    "reqId": "1544917804813",
    "data": {
        "mixId": "1544917804641"
    }
    }




Method : **post**

Path : **/hookahMix**

Request body parameters:

| Name        | Required           | Value           |
| :------------- |:-------------:|:-------------| 
|hookahMasterId |Y| |
| amount     |Y| string with amount of order, received from [orderAmountCounting request](https://github.com/istominaver/HookahsServer/wiki/orderAmountCounting-request) |
| clientName     |Y| string with client name |
| peopleCount     |Y| string with number of people, who smoke |
| hookahMasterId     |Y| string with hookah master identifier, who makes hookah |
| hookahs     |Y| list of hookahs info, received from [hookahMenu request](https://github.com/istominaver/HookahsServer/wiki/hookahMenu-request) |
| phoneNumber     |Y| string with client phone number, who makes order |
| tableNumber     |Y| string with table number, where client sits |
| restaurantId     |Y| string with restaurant identification, restaurantId from [restaurantsList request](https://github.com/istominaver/HookahsServer/wiki/restaurantsList-request) |
| dueDate     |Y| string with date of order |

Request body example:

    {
    "amount": "334",
    "clientId": "3",
    "clientName": "clientName",
    "peopleCount": "9",
    "hookahMasterId": "0",
    "hookahs": [
      {
      "categoryId": "sour",
      "description": "Нужно взбодриться, проснуться или зарядиться энергией для новых свершений? Аромат лимона, апельсина и грейпфрута непременно пробудит активность и поднимет настроение.",
      "filling": "water",
      "hookahBowl": "clay",
      "imageURL": "https://infohookah.ru/wp-content/uploads/2017/12/680035-citrus-8fcd7.jpg",
      "likes": 17,
      "mixId": "0",
      "name": "Цитрусовый",
      "price": 222,
      "restaurantId": "0",
      "strength": "middle",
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
      ]
    }
    ],
    "phoneNumber": "0",
    "tableNumber": "12",
    "restaurantId": "0",
    "dueDate": "123"
    }

Response example: ...