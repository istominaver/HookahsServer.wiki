Method : **get**

Path : **/restaurantsList**

**Response parameters** : see core parameters on [Home page](https://github.com/istominaver/HookahsServer/wiki).

**Response data**:

| Name        | Value           | Sample           |
| ------------- |:-------------:|:-------------:|  
| restaurants     | array that indicates what kind of request was done | "mixesList" |
| result     | string that indicates if result of request execution was success or not | "ok" |
| reqId     | string with unique request identifier | "1540760755020" |
| data     | object that includes the results of request execution | _see sample of response data in any request description, for example_ [restaurantsList](https://github.com/istominaver/HookahsServer/wiki/restaurantsList-request) |

Response example:

    {
    "action":"restaurantsList",
    "result":"ok",
    "reqId":"1540761182439",
    "data":{
      "restaurants":[
         {
            "photos":[
               "https://images-na.ssl-images-amazon.com/images/I/71045ao6bEL._SY879_.jpg",
               "https://media-cdn.tripadvisor.com/media/photo-s/13/4b/c0/bd/panda-hookah.jpg",
               "https://i.ytimg.com/vi/gEcVRgayFUM/maxresdefault.jpg"
            ],
            "likes":41,
            "contacts":"Телефон: 097 997 8800",
            "workTimeDescription":"Пн: 11:00–23:00\nВт: 11:00–23:00\nСр: 11:00–23:00\nЧт: 11:00–23:00\nПт: 11:00–00:00\nСб: 11:00–00:00\nВс: 11:00–23:00",
            "workTime":{
               "Tu":"11:00–23:00",
               "Mo":"11:00–23:00",
               "Su":"11:00–23:00",
               "Th":"11:00–23:00",
               "Fr":"11:00–00:00",
               "Sa":"11:00–00:00",
               "We":"11:00–23:00"
            },
            "address":{
               "city":"Днепр",
               "house":"1",
               "street":"вулиця Барикадна"
            },
            "description":"Panda Hookah был основан в 2016 году. Наши преимущества - качественные кальяны и огромный выбор табаков.",
            "name":"Panda Hookah",
            "addressDescription":"вулиця Барикадна, 1",
            "restaurantId":"2"
         },
         {
            "photos":[
               "https://upload.wikimedia.org/wikipedia/commons/5/58/The_Phoenix_Bar%2C_Broughton_Street%2C_Edinburgh_01.jpg",
               "https://media-cdn.tripadvisor.com/media/photo-s/03/25/1b/92/phoenix-bar-bistro.jpg",
               "https://media.lasvegasweekly.com/img/photos/2015/02/17/The_Phoenix_cr_Nick_Coletsos_t1000.jpg?c76bf34eada957f64a0b14990027a576ff9bf379"
            ],
            "likes":44,
            "contacts":"Телефон: 097 997 8800",
            "workTimeDescription":"Пн: 11:00–18:00\nВт: 11:00–23:00\nСр: 11:00–23:00\nЧт: 11:00–23:00\nПт: 11:00–00:00\nСб: 11:00–00:00\nВс: 11:00–23:00",
            "workTime":{
               "Tu":"11:00–23:00",
               "Mo":"11:00–18:00",
               "Su":"11:00–23:00",
               "Th":"11:00–23:00",
               "Fr":"11:00–00:00",
               "Sa":"11:00–00:00",
               "We":"11:00–23:00"
            },
            "address":{
               "city":"Днепр",
               "house":"11",
               "street":"вулиця Виконкомівська"
            },
            "description":"Phoenix bar / Феникс суши шиша пицца бар - Здесь Вас всегда рады видеть, напоить чашечкой кофе (и не только), угостить вкусной атмосферой и составить Вам приятную компанию.",
            "name":"Phoenix Bar",
            "addressDescription":"вулиця Виконкомівська, 11",
            "restaurantId":"8"
         },
         {
            "photos":[
               "https://cdn.vox-cdn.com/thumbor/8y7aLb3NWf_LYywCg91iLUwPMQk=/0x0:2400x1590/1200x800/filters:focal(1008x603:1392x987)/cdn.vox-cdn.com/uploads/chorus_image/image/57764707/Tap_Room_1_High_Res.0.jpg",
               "https://i.ytimg.com/vi/OerVJUou7Bo/maxresdefault.jpg",
               "https://static.dezeen.com/uploads/2018/02/patent-pending-patent-coffee-nomad-manhattan-ne-york-carpenter-mason-simmer_dezeen_hero1-852x479.jpg"
            ],
            "likes":41,
            "contacts":"Телефон: 097 997 8800",
            "workTimeDescription":"Пн: 11:00–18:00\nВт: 11:00–23:00\nСр: 11:00–23:00\nЧт: 11:00–23:00\nПт: 11:00–00:00\nСб: 11:00–00:00\nВс: 11:00–23:00",
            "workTime":{
               "Tu":"11:00–23:00",
               "Mo":"11:00–18:00",
               "Su":"11:00–23:00",
               "Th":"11:00–23:00",
               "Fr":"11:00–00:00",
               "Sa":"11:00–00:00",
               "We":"11:00–23:00"
            },
            "address":{
               "city":"Днепр",
               "house":"36",
               "street":"вулиця Шевченка"
            },
            "description":"Забиваем кальяны от воздушно-сладких девичьих, до «убивающе крепких» для суровых ковбоев.",
            "name":"SpeakEasy",
            "addressDescription":"вулиця Шевченка, 36",
            "restaurantId":"9"
         },
         {
            "photos":[
               "https://objor.com/uploads/posts/2018-2/8485-1-5a7dcb4e6b7ad.jpeg",
               "https://objor.com/uploads/posts/2018-2/8485-8-5a7dcb596556d.jpeg",
               "https://i8.photo.2gis.com/images/branch/105/14777436288765488_43fa_946x156.jpg"
            ],
            "likes":46,
            "contacts":"Телефон: 097 997 8800",
            "workTimeDescription":"Пн: 11:00–23:00\nВт: 11:00–23:00\nСр: 11:00–23:00\nЧт: 11:00–23:00\nПт: 11:00–00:00\nСб: 11:00–00:00\nВс: 11:00–23:00",
            "workTime":{
               "Tu":"11:00–23:00",
               "Mo":"11:00–23:00",
               "Su":"11:00–23:00",
               "Th":"11:00–23:00",
               "Fr":"11:00–00:00",
               "Sa":"11:00–00:00",
               "We":"11:00–23:00"
            },
            "address":{
               "city":"Днепр",
               "house":"6А",
               "street":"провулок Євгена Коновальця"
            },
            "description":"Кальян Бар Терки — это гастро-паб, который сочетает в себе вкусное и современное меню, стильный дизайн и великолепное обслуживание.",
            "name":"Кальян Бар Терки",
            "addressDescription":"провулок Євгена Коновальця, 6А",
            "restaurantId":"1"
         },
         {
            "photos":[
               "https://igx.4sqi.net/img/general/558x200/428539178_8eQOgd4QHYdGQNDhcLsAPVbDeq4qD53Y-xkcO8_Y2pE.jpg",
               "https://igx.4sqi.net/img/general/558x200/393951819_1N5Eb1Gzq7SA9XhfwX_YjFv-yrJYQd3Q-S6jDqXDAa0.jpg",
               "https://igx.4sqi.net/img/general/200x200/170794042_SAXH5xx4u84iOQ0W-0kLwia6OpWBx7o7sIZCEVWN_eA.jpg"
            ],
            "likes":499,
            "contacts":"Телефон: 097 997 8800",
            "workTimeDescription":"Пн: 11:00–18:00\nВт: 11:00–23:00\nСр: 11:00–23:00\nЧт: 11:00–23:00\nПт: 11:00–00:00\nСб: 11:00–00:00\nВс: 11:00–23:00",
            "workTime":{
               "Tu":"11:00–23:00",
               "Mo":"11:00–18:00",
               "Su":"11:00–23:00",
               "Th":"11:00–23:00",
               "Fr":"11:00–00:00",
               "Sa":"11:00–00:00",
               "We":"11:00–23:00"
            },
            "address":{
               "city":"Днепр",
               "house":"2",
               "street":"вулиця Олеся Гончара"
            },
            "description":"Malinki был основан в 2016 году. Наши преимущества - качественные кальяны и огромный выбор табаков.",
            "name":"Malinki",
            "addressDescription":"вулиця Олеся Гончара, 2",
            "restaurantId":"6"
         },
         {
            "photos":[
               "https://media-cdn.tripadvisor.com/media/photo-s/0b/49/4c/ec/caption.jpg",
               "https://his.ua/img/articles/cROJ8IK1l5.jpg",
               "https://his.ua/img/articles/q4AWMc3fMm.jpg"
            ],
            "likes":1324567,
            "contacts":"Телефон: 097 997 8800",
            "workTimeDescription":"Пн: 11:00–23:00\nВт: 11:00–23:00\nСр: 11:00–23:00\nЧт: 11:00–23:00\nПт: 11:00–00:00\nСб: 11:00–00:00\nВс: 11:00–23:00",
            "workTime":{
               "Tu":"11:00–23:00",
               "Mo":"11:00–23:00",
               "Su":"11:00–23:00",
               "Th":"11:00–23:00",
               "Fr":"11:00–00:00",
               "Sa":"11:00–00:00",
               "We":"11:00–23:00"
            },
            "address":{
               "city":"Днепр",
               "house":"20",
               "street":"вулиця Гоголя"
            },
            "description":"Голый Шеф — это гастро-паб, который сочетает в себе вкусное и современное меню, стильный дизайн и великолепное обслуживание.",
            "name":"Голый шеф",
            "addressDescription":"вулиця Гоголя, 20",
            "restaurantId":"0"
         },
         {
            "photos":[
               "https://cdn4.pokupon.ua/uploaded/merchant_page_images/28575/data/large1200/%D1%81%D0%BC%D0%BE%D0%BA%D0%B84.jpg",
               "https://cdn6.pokupon.ua/uploaded/merchant_page_images/28574/data/large1200/%D1%81%D0%BC%D0%BE%D0%BA%D0%B83.jpg",
               "https://scontent-atl3-1.cdninstagram.com/vp/8023d44ab3dd4a865f0e95dfbc6a57b8/5C2A34F4/t51.2885-15/e35/31738534_224279101668555_4776385743507423232_n.jpg"
            ],
            "likes":43,
            "contacts":"Телефон: 097 997 8800",
            "workTimeDescription":"Пн: 11:00–23:00\nВт: 11:00–23:00\nСр: 11:00–23:00\nЧт: 11:00–23:00\nПт: 11:00–00:00\nСб: 11:00–00:00\nВс: 11:00–23:00",
            "workTime":{
               "Tu":"11:00–23:00",
               "Mo":"11:00–23:00",
               "Su":"11:00–23:00",
               "Th":"11:00–23:00",
               "Fr":"11:00–00:00",
               "Sa":"11:00–00:00",
               "We":"11:00–23:00"
            },
            "address":{
               "city":"Днепр",
               "house":"1",
               "street":"вулиця Барикадна"
            },
            "description":"MoneySmoke был основан в 2016 году. Наши преимущества - качественные кальяны и огромный выбор табаков.",
            "name":"MoneySmoke",
            "addressDescription":"вулиця Барикадна, 1",
            "restaurantId":"5"
         },
         {
            "photos":[
               "https://igx.4sqi.net/img/general/200x200/142054788_iHh_HPx_ADLKxUwlGbzPGn7z92Taqq5seq-IPkqeWS4.jpg",
               "https://igx.4sqi.net/img/general/200x200/34613037_DX9zKDUQkJua4WiCW2HXpjBC0_br7jBak4Xhd-_0gVk.jpg",
               "https://igx.4sqi.net/img/general/200x200/142054788_1HJQqF-jjflIpmXrQha74Zq541nVZ8NxefjgQKP3n1o.jpg"
            ],
            "likes":45,
            "contacts":"Телефон: 097 997 8800",
            "workTimeDescription":"Пн: 11:00–23:00\nВт: 11:00–23:00\nСр: 11:00–23:00\nЧт: 11:00–23:00\nПт: 11:00–00:00\nСб: 11:00–00:00\nВс: 11:00–23:00",
            "workTime":{
               "Tu":"11:00–23:00",
               "Mo":"11:00–23:00",
               "Su":"11:00–23:00",
               "Th":"11:00–23:00",
               "Fr":"11:00–00:00",
               "Sa":"11:00–00:00",
               "We":"11:00–23:00"
            },
            "address":{
               "city":"Днепр",
               "house":"1",
               "street":"вулиця Михайла Грушевського"
            },
            "description":"Kaif был основан в 2016 году. Наши преимущества - качественные кальяны и огромный выбор табаков.",
            "name":"Kaif",
            "addressDescription":"вулиця Михайла Грушевського, 1",
            "restaurantId":"4"
         },
         {
            "photos":[
               "https://igx.4sqi.net/img/general/200x200/7197181_me60UdJqU8MuF9vP7m5hG6N3pIr_P7HTGMxxEhg_1s8.jpg",
               "https://igx.4sqi.net/img/general/200x200/27644348_d0s0d5Ir1xxLDUEbcTpqohL_6Vv_GfYY9r8Htj_femQ.jpg",
               "https://cdn5.pokupon.ua/uploaded/merchant_pages/19267/logos/original/%D0%B4%D0%B6%D0%B5%D0%BC%D0%B8.PNG"
            ],
            "likes":41,
            "contacts":"Телефон: 097 997 8800",
            "workTimeDescription":"Пн: 11:00–18:00\nВт: 11:00–23:00\nСр: 11:00–23:00\nЧт: 11:00–23:00\nПт: 11:00–00:00\nСб: 11:00–00:00\nВс: 11:00–23:00",
            "workTime":{
               "Tu":"11:00–23:00",
               "Mo":"11:00–18:00",
               "Su":"11:00–23:00",
               "Th":"11:00–23:00",
               "Fr":"11:00–00:00",
               "Sa":"11:00–00:00",
               "We":"11:00–23:00"
            },
            "address":{
               "city":"Днепр",
               "house":"18",
               "street":"вулиця Глінки"
            },
            "description":"Jamie Place был основан в 2016 году. Наши преимущества - качественные кальяны и огромный выбор табаков.",
            "name":"Jamie Place",
            "addressDescription":"вулиця Глінки, 18",
            "restaurantId":"7"
         },
         {
            "photos":[
               "https://cdn2.pokupon.ua/uploaded/new_campaign_pictures/251641/data/main720x340/2.jpg",
               "https://cdn2.pokupon.ua/uploaded/new_campaign_pictures/251642/data/main720x340/4.jpg",
               "https://scontent-dfw5-1.cdninstagram.com/vp/05fdf6596d06fce84348b2f93d1c9a4a/5C06D347/t51.2885-15/e35/s480x480/38527117_684942935202267_2766264246374236160_n.jpg"
            ],
            "likes":48,
            "contacts":"Телефон: 097 997 8800",
            "workTimeDescription":"Пн: 11:00–23:00\nВт: 11:00–23:00\nСр: 11:00–23:00\nЧт: 11:00–23:00\nПт: 11:00–00:00\nСб: 11:00–00:00\nВс: 11:00–23:00",
            "workTime":{
               "Tu":"11:00–23:00",
               "Mo":"11:00–23:00",
               "Su":"11:00–23:00",
               "Th":"11:00–23:00",
               "Fr":"11:00–00:00",
               "Sa":"11:00–00:00",
               "We":"11:00–23:00"
            },
            "address":{
               "city":"Днепр",
               "house":"9",
               "street":"вулиця В’ячеслава Липинського"
            },
            "description":"mescalito.dp был основан в 2016 году. Наши преимущества - качественные кальяны и огромный выбор табаков.",
            "name":"mescalito.dp",
            "addressDescription":"вулиця В’ячеслава Липинського, 9",
            "restaurantId":"3"
         }
      ]
    }
    }