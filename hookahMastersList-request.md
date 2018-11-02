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

        http://<host>:<port>/hookahMastersList

Response:

2. Receive hookah masters list by city "Днепр":

        http://<host>:<port>/hookahMastersList?city=Днепр

Response:

3. Receive hookah masters list by restaurantId "0":

        http://<host>:<port>/hookahMastersList?restaurantId=0

Responce:


     