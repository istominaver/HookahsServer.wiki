Method : **put**

Path : **/startWorkingDay**

Query parameters:

| Name        | Required           | Value           |
| :------------- |:-------------:|:-------------| 
| hookahMasterId     |Y| string with hookah master identifier, who makes hookah |
| restaurantId     |N| string with restaurant identification, restaurantId from [restaurantsList request](https://github.com/istominaver/HookahsServer/wiki/restaurantsList-request) |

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