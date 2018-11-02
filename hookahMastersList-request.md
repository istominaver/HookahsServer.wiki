# ХХХ The page needs editing ХХХ

Method : **get**

Path : **/hookahMakersList**

Query parameters:

| Name        | Required           | Value           |
| :------------- |:-------------:|:-------------| 
| restaurantId     |N| string with restaurant identification, restaurantId from [restaurantsList request](https://github.com/istominaver/HookahsServer/wiki/restaurantsList-request) |
| city     |N| string with city name (Cyrillic) |

You can make request with one of the filters:
  1. city
  2. restaurantId

Request exemples:

1. Receive list with all of the hookah masters:

        http://<host>:<port>/hookahMakersList

2. Receive hookah masters list by city "Днепр":

        http://<host>:<port>/hookahMakersList?city=Днепр

Response:

3. Receive hookah masters list by restaurantId "0":

        http://<host>:<port>/hookahMakersList?restaurantId=0

Responce:


     {
    "action":"hookahMastersList",
    "result":"ok",
    "reqId":"1541009782089",
    "data":{
      "hookahMakers":[
         {
            "imageUrl":"https://i.work.ua/sent_photo/2/7/b/27bb87b44bf56ef5c71439c8b2dc2ca7.jpg",
            "hookahMasterId":"6",
            "likes":676567,
            "description":"lkjhgfhjk.",
            "restourantId":"1",
            "name":"S",
            "atWork":"true"
         },
         {
            "imageUrl":"https://media-cdn.tripadvisor.com/media/photo-s/0b/ab/fb/1f/caption.jpg",
            "hookahMasterId":"5",
            "likes":667,
            "description":"lkjhgfhjk.",
            "restourantId":"0",
            "name":"SG",
            "atWork":"true"
         }
      ]
    }
    }