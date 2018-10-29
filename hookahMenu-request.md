Method : **get**

Path : **/hookahMenu**

Query parameters:

| Name        | Value           |
| ------------- |:-------------:| 
| restaurantId     | string with restaurant identification, restaurantId from [restaurantsList request](https://github.com/istominaver/HookahsServer/wiki/restaurantsList-request) |

Request exemple:

    http://<host>:<port>/mixesList?restaurantId=0

Response:

    {
    "action":"mixesList",
    "result":"ok",
    "reqId":"1540760755020",
    "data":{
      "restaurantId":"0",
      "categories":[
         {
            "imageURL":"https://stopparodontoz.ru/wp-content/uploads/2017/04/privkus-kislogo-1.png",
            "name":"Кислые",
            "categoryId":"sour",
            "mixes":[
               {
                  "filling":"water",
                  "mixId":"2",
                  "likes":"1740",
                  "categoryId":"sour",
                  "strength":"middle",
                  "description":"Ярко-кислый микс с послевкусием вишни. Классический кислый микс, который поправит любое настроение.",
                  "price":"184",
                  "name":"Имбирный коктейль",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Afzal",
                        "sort":"Имбирный коктейль"
                     },
                     {
                        "brand":"Nakhla",
                        "sort":"Лимон"
                     },
                     {
                        "brand":"Afzal",
                        "sort":"Вишня"
                     }
                  ],
                  "imageURL":"https://ru.inshaker.com/uploads/cocktail/hires/272/1536956226-Sour-Cherry__highres.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"8",
                  "likes":"443",
                  "categoryId":"sour",
                  "strength":"strong",
                  "description":"Ярко-кислый вкус, советуем всем, кто хочет действительно кислого аромата.",
                  "price":"234",
                  "name":"Ice Lemon",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Serbetli",
                        "sort":"Ice Lemon"
                     },
                     {
                        "brand":"Darkside",
                        "sort":"Green Beam"
                     },
                     {
                        "brand":"Daily Hookah",
                        "sort":"Клюквиум"
                     }
                  ],
                  "imageURL":"https://www.bigjuiceuk.co.uk/img/p/9/1/91.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"1",
                  "likes":"170",
                  "categoryId":"sour",
                  "strength":"middle",
                  "description":"Кислый вкус клюквы с небольшой горчинкой корки грейпфрута. Не так давно вышел новый вкус Афзала - грейпфрут, в числе других 9 вкусов. Спешите попробовать их в миксах.",
                  "price":"222",
                  "name":"Клюква-Грейпфрут",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Afzal",
                        "sort":"Грейпфрут"
                     },
                     {
                        "brand":"Daily Hooka",
                        "sort":"Клюквиум"
                     },
                     {
                        "brand":"Afzal",
                        "sort":"Клюква"
                     }
                  ],
                  "imageURL":"https://st.depositphotos.com/1976935/2107/i/950/depositphotos_21075833-stock-photo-background-of-heap-fresh-red.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"6",
                  "likes":"43",
                  "categoryId":"sour",
                  "strength":"light",
                  "description":"Ярко-кислый вкус, советуем всем, кто хочет действительно кислого аромата.",
                  "price":"237",
                  "name":"Мармелданые дольки",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Serbetli",
                        "sort":"Мармелданые дольки"
                     },
                     {
                        "brand":"Daily Hookah",
                        "sort":"Лимоний"
                     },
                     {
                        "brand":"Afzal",
                        "sort":"Имбирный коктейль"
                     }
                  ],
                  "imageURL":"https://images.ua.prom.st/781624864_w640_h640_130_12.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"0",
                  "likes":"17",
                  "categoryId":"sour",
                  "strength":"middle",
                  "description":"Нужно взбодриться, проснуться или зарядиться энергией для новых свершений? Аромат лимона, апельсина и грейпфрута непременно пробудит активность и поднимет настроение.",
                  "price":"222",
                  "name":"Цитрусовый",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Serbetli",
                        "sort":"Грейпфрут"
                     },
                     {
                        "brand":"Serbetli",
                        "sort":"Лимон"
                     },
                     {
                        "brand":"Afzal",
                        "sort":"Апельсин"
                     }
                  ],
                  "imageURL":"https://infohookah.ru/wp-content/uploads/2017/12/680035-citrus-8fcd7.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"5",
                  "likes":"1733",
                  "categoryId":"sour",
                  "strength":"strong",
                  "description":"Кисло-свежий общий вкус, манго чувствуется на выдохе.",
                  "price":"234",
                  "name":"Мохито",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Nakhla",
                        "sort":"Мохито"
                     },
                     {
                        "brand":"Darkside",
                        "sort":"Redberry"
                     },
                     {
                        "brand":"Darkside",
                        "sort":"Mango Lassi"
                     }
                  ],
                  "imageURL":"http://sushi-town.com.ua/wp-content/uploads/2017/10/%D0%9C%D0%BE%D1%85%D0%B8%D1%82%D0%BE-600x600.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"4",
                  "likes":"1773",
                  "categoryId":"sour",
                  "strength":"middle",
                  "description":"Кислый микс с мандариновым привкусом.",
                  "price":"232",
                  "name":"Лимон",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Nakhla",
                        "sort":"Лимон"
                     },
                     {
                        "brand":"Daily Hooka",
                        "sort":"Танжериниус"
                     }
                  ],
                  "imageURL":"https://www.almanaturals.net/sites/default/files/product-images/lemon.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"7",
                  "likes":"433",
                  "categoryId":"sour",
                  "strength":"middle",
                  "description":"Ярко-кислый вкус, советуем всем, кто хочет действительно кислого аромата.",
                  "price":"234",
                  "name":"Code Red",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Serbetli",
                        "sort":"Code Red"
                     },
                     {
                        "brand":"Nakhla",
                        "sort":"Космополитен"
                     },
                     {
                        "brand":"Serbetli",
                        "sort":"Lime Lychee"
                     }
                  ],
                  "imageURL":"http://www.menu.ck.ua/wp-content/uploads/cosmopolitan.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"3",
                  "likes":"1770",
                  "categoryId":"sour",
                  "strength":"middle",
                  "description":"Кисло-сладкий микс с послевкусием табачного листа и кислинки Мимона.",
                  "price":"231",
                  "name":"Вишня",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Танжирс",
                        "sort":"Mimon"
                     },
                     {
                        "brand":"Nakhla",
                        "sort":"Вишня"
                     },
                     {
                        "brand":"Afzal",
                        "sort":"Вишня"
                     }
                  ],
                  "imageURL":"https://edaplus.info/food_pictures/cherry.jpg",
                  "restaurantId":"0"
               }
            ]
         },
         {
            "imageURL":"https://shkolazhizni.ru/img/content/i101/101692_or.jpg",
            "name":"Сладкие",
            "categoryId":"sweet",
            "mixes":[
               {
                  "filling":"water",
                  "mixId":"18",
                  "likes":"43433",
                  "categoryId":"sweet",
                  "strength":"light",
                  "description":"Изысканный десерт для гурманов подают не в каждом ресторане.",
                  "price":"333",
                  "name":"Персик в шоколаде",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Afzal",
                        "sort":"Персик"
                     },
                     {
                        "brand":"Afzal",
                        "sort":"Кокос"
                     },
                     {
                        "brand":"Adalya",
                        "sort":"Milk Chocolate"
                     }
                  ],
                  "imageURL":"https://кальян.рф/wp-content/uploads/2016/11/persiki-v-shokolade-vkys-tabaka.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"16",
                  "likes":"4333",
                  "categoryId":"sweet",
                  "strength":"strong",
                  "description":"Интересное сочетание свежей мяты и сладкого шкоолада в выпечке не оставляет равнодушным никого. Почему бы не использовать такой микс в шише?Наш вариант крепкий, не курите на голодный желудок 😉.",
                  "price":"232",
                  "name":"Шоколадно-мятный кекс",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Tangiers",
                        "sort":"Chocolate Mint"
                     },
                     {
                        "brand":"D-mini",
                        "sort":"Перечная мята"
                     },
                     {
                        "brand":"Darkside",
                        "sort":"Supernova"
                     }
                  ],
                  "imageURL":"https://кальян.рф/wp-content/uploads/2016/11/myatno-shokoladnyy-tabak-v-kalian.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"13",
                  "likes":"173",
                  "categoryId":"sweet",
                  "strength":"middle",
                  "description":"Помните какой ажиотаж вызвала ванильная кока-кола в свое время? Напиток буквально сметали с магазинных прилавков. Предлагаем вспомнить вкус прошлого.",
                  "price":"222",
                  "name":"Vanilla Cola",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Serbetli",
                        "sort":"Кола"
                     },
                     {
                        "brand":"Al Fackher",
                        "sort":"Ванильный таба"
                     },
                     {
                        "brand":"Daily Hooka",
                        "sort":"Сливки"
                     }
                  ],
                  "imageURL":"https://кальян.рф/wp-content/uploads/2016/05/sladkie-vkusy-kaljanov.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"9",
                  "likes":"137",
                  "categoryId":"sweet",
                  "strength":"light",
                  "description":"Частенько хочется побаловаться сладким, но скоро лето и нужно беречь фигуру. Да, даже парням 😉Тем, кто любит кальян не стоит переживать — дымный может заменить любимые сладости и десерты без ущерба для вашей талии.",
                  "price":"232",
                  "name":"Банан в шоколаде",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Serbetli",
                        "sort":"Банан"
                     },
                     {
                        "brand":"Serbetli",
                        "sort":"Лимон"
                     },
                     {
                        "brand":"Afzal",
                        "sort":"Апельсин"
                     }
                  ],
                  "imageURL":"https://кальян.рф/wp-content/uploads/2016/05/sladkij-tabak-kaljana.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"11",
                  "likes":"1740",
                  "categoryId":"sweet",
                  "strength":"light",
                  "description":"Микс простой, но очень приятный.",
                  "price":"332",
                  "name":"Мороженое с фруктами",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Al Ajamy",
                        "sort":"Ice kiwi lemon"
                     },
                     {
                        "brand":"Nakhla",
                        "sort":"Малина"
                     }
                  ],
                  "imageURL":"https://кальян.рф/wp-content/uploads/2016/05/kislo-sladkij-kaljan.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"12",
                  "likes":"10",
                  "categoryId":"sweet",
                  "strength":"middle",
                  "description":"Фруктовый десерт, который не уступает в сладости выпечке.",
                  "price":"322",
                  "name":"Сладкое наслаждение",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Al Fakher",
                        "sort":"Виноград"
                     },
                     {
                        "brand":"Al Fakher",
                        "sort":"Лесные ягоды"
                     },
                     {
                        "brand":"Al Fakher",
                        "sort":"Клубника"
                     }
                  ],
                  "imageURL":"https://кальян.рф/wp-content/uploads/2016/05/kislo-sladkij-miks-kaljana.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"17",
                  "likes":"4343",
                  "categoryId":"sweet",
                  "strength":"light",
                  "description":"Микс придуман известным кальянным блогером Давой Дымом, понравится ли он вам?",
                  "price":"122",
                  "name":"Шоколадное мороженое с базиликом",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Darkside",
                        "sort":"Basil Blast"
                     },
                     {
                        "brand":"Darkside",
                        "sort":"Dark Icecream"
                     },
                     {
                        "brand":"Darkside",
                        "sort":"Supernova"
                     }
                  ],
                  "imageURL":"https://кальян.рф/wp-content/uploads/2016/11/sladkyi-miks-ot-dava-dym-1.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"10",
                  "likes":"170",
                  "categoryId":"sweet",
                  "strength":"middle",
                  "description":"Неповторимое сочетание корицы, кардамона, вишневой косточки и цитруса. Запах зимних праздников!",
                  "price":"334",
                  "name":"Рождественские сладости",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Social Smoke",
                        "sort":"Ящик Пандоры"
                     },
                     {
                        "brand":"Tangiers",
                        "sort":"Ololiuqui"
                     }
                  ],
                  "imageURL":"https://кальян.рф/wp-content/uploads/2016/05/sladkie-vkusy-tabaka-kaljana-1068x601.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"15",
                  "likes":"433",
                  "categoryId":"sweet",
                  "strength":"light",
                  "description":"Изысканный десерт для гурманов подают не в каждом ресторане.",
                  "price":"222",
                  "name":"Кофейный чизкейк",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Adalya",
                        "sort":"Ice Coffee"
                     },
                     {
                        "brand":"Adalya",
                        "sort":"Wind of Amazon"
                     },
                     {
                        "brand":"Serbetli",
                        "sort":"Cotton Candy"
                     }
                  ],
                  "imageURL":"https://images.ua.prom.st/781624864_w640_h640_130_12.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"14",
                  "likes":"133",
                  "categoryId":"sweet",
                  "strength":"strong",
                  "description":"Пирожные, которые покорили мир, теперь в вашем кальяне 😉.",
                  "price":"122",
                  "name":"Французский макарон",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Darkside",
                        "sort":"French Macaroon"
                     },
                     {
                        "brand":"Nakhla",
                        "sort":"Лимон"
                     }
                  ],
                  "imageURL":"https://кальян.рф/wp-content/uploads/2016/11/macaron-desert-vkys-kaliana.jpg",
                  "restaurantId":"0"
               }
            ]
         },
         {
            "imageURL":"http://www.poleznenko.ru/wp-content/uploads/2013/04/mjatnyj-chaj-pohudenie.jpg",
            "name":"Мятные",
            "categoryId":"mint",
            "mixes":[
               {
                  "filling":"water",
                  "mixId":"22",
                  "likes":"120",
                  "categoryId":"mint",
                  "strength":"middle",
                  "description":"Как освежиться в летнюю жару кальянчиком? Думаете, не получится – ошибаетесь! Специально для любителей летнего релакса в компании друзей и, конечно, кальяна.",
                  "price":"134",
                  "name":"Свежий разговор",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Al Fakher",
                        "sort":"Лимон"
                     },
                     {
                        "brand":"Al Fakher",
                        "sort":"Двойное Яблоко"
                     },
                     {
                        "brand":"Al Fakher",
                        "sort":"Перечная мята"
                     }
                  ],
                  "imageURL":"https://kalyanmiks.ru/wp-content/uploads/2015/11/20151906113711-550x300.jpg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"19",
                  "likes":"137",
                  "categoryId":"mint",
                  "strength":"light",
                  "description":"Как освежиться в летнюю жару кальянчиком? Думаете, не получится – ошибаетесь! Специально для любителей летнего релакса в компании друзей и, конечно, кальяна. Приятного расслабления!",
                  "price":"123",
                  "name":"Ямайка",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Serbetli",
                        "sort":"Перечная мята"
                     },
                     {
                        "brand":"Serbetli",
                        "sort":"Двойное яблоко"
                     }
                  ],
                  "imageURL":"https://samozames.com.ua/image/cache/catalog/statya/lime-320x320.jpgg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"20",
                  "likes":"1370",
                  "categoryId":"mint",
                  "strength":"middle",
                  "description":"Как освежиться в летнюю жару кальянчиком? Думаете, не получится – ошибаетесь! Специально для любителей летнего релакса в компании друзей и, конечно, кальяна. Легкого понимания!",
                  "price":"218",
                  "name":"Тик Так",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Social Smoke",
                        "sort":"Перечная мята"
                     }
                  ],
             "imageURL":"https://irmag.ru/media/cache/catalog_element_popup/uploads/files/2018/07/06/766bd678b85cb9828a58e100d7b60e274545e15d.jpeg",
                  "restaurantId":"0"
               },
               {
                  "filling":"water",
                  "mixId":"21",
                  "likes":"1730",
                  "categoryId":"mint",
                  "strength":"light",
                  "description":"Как освежиться в летнюю жару кальянчиком? Думаете, не получится – ошибаетесь! Специально для любителей летнего релакса в компании друзей и, конечно, кальяна. Благородных мыслей!",
                  "price":"183",
                  "name":"Современный эстет",
                  "hookahBowl":"clay",
                  "tabacсo":[
                     {
                        "brand":"Al Ajamy",
                        "sort":"Перечная мята"
                     },
                     {
                        "brand":"Nakhla",
                        "sort":"Александрийское яблоко"
                     }
                  ],
                  "imageURL":"https://madeser.com.ua/1542-thickbox_default/al-fakher-dva-yabloka-i-myata-50-g.jpg",
                  "restaurantId":"0"
               }
            ]
         },
         {
            "imageURL":"https://img1.cookjournal.ru/2015/06/02/HQ3WDT0n_p1.jpg",
            "name":"Фруктовые",
            "id":"fruit",
            "mixes":[

            ]
         },
         {
            "imageURL":"http://creativpodiya.com/wp-content/uploads/%D1%88%D0%B0%D0%BC%D0%BF%D0%B0%D0%BD%D1%81%D0%BA%D0%BE%D0%B5.jpg",
            "name":"Экзотик",
            "categoryId":"exotic",
            "mixes":[

            ]
         }
      ]
    }
    }