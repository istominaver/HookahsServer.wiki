Method : **get**

Path : **/mixesList**

Query parameters:
  
    name : restaurantId
    value: string with restaurant identification, restaurantId from [restaurantsList request](https://github.com/istominaver/HookahsServer/wiki/restaurantsList-request)

Request exemple:

    http://<host>:<port>/mixesList?restaurantId=0

Response:

    {
    "action": "mixesList",
    "result": "ok",
    "reqestId": 1540650459132,
    "requestData": {
        "restaurantId": "0"
    },
    "data": {
        "categoriesList": {
            "restaurantId": "0",
            "categories": [
                {
                    "imgUrl": "https://stopparodontoz.ru/wp-content/uploads/2017/04/privkus-kislogo-1.png",
                    "name": "Кислые",
                    "id": "sour"
                },
                {
                    "imgUrl": "https://shkolazhizni.ru/img/content/i101/101692_or.jpg",
                    "name": "Сладкие",
                    "id": "sweet"
                },
                {
                    "imgUrl": "http://www.poleznenko.ru/wp-content/uploads/2013/04/mjatnyj-chaj-pohudenie.jpg",
                    "name": "Мятные",
                    "id": "mint"
                },
                {
                    "imgUrl": "https://img1.cookjournal.ru/2015/06/02/HQ3WDT0n_p1.jpg",
                    "name": "Фруктовые",
                    "id": "fruit"
                },
                {
                    "imgUrl": "http://creativpodiya.com/wp-content/uploads/%D1%88%D0%B0%D0%BC%D0%BF%D0%B0%D0%BD%D1%81%D0%BA%D0%BE%D0%B5.jpg",
                    "name": "Экзотик",
                    "id": "exotic"
                }
            ]
        }
    },
    "mixesList": [
        {
            "filling": "water",
            "mixId": "22",
            "mixName": "Свежий разговор",
            "likes": "120",
            "categoryId": "mint",
            "strength": "middle",
            "mixDescription": "Как освежиться в летнюю жару кальянчиком? Думаете, не получится – ошибаетесь! Специально для любителей летнего релакса в компании друзей и, конечно, кальяна.",
            "mixImg": "https://kalyanmiks.ru/wp-content/uploads/2015/11/20151906113711-550x300.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Al Fakher",
                    "sort": "Лимон"
                },
                {
                    "brand": "Al Fakher",
                    "sort": "Двойное Яблоко"
                },
                {
                    "brand": "Al Fakher",
                    "sort": "Перечная мята"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "18",
            "mixName": "Персик в шоколаде",
            "likes": "43433",
            "categoryId": "sweet",
            "strength": "light",
            "mixDescription": "Изысканный десерт для гурманов подают не в каждом ресторане.",
            "mixImg": "https://кальян.рф/wp-content/uploads/2016/11/persiki-v-shokolade-vkys-tabaka.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Afzal",
                    "sort": "Персик"
                },
                {
                    "brand": "Afzal",
                    "sort": "Кокос"
                },
                {
                    "brand": "Adalya",
                    "sort": "Milk Chocolate"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "16",
            "mixName": "Шоколадно-мятный кекс",
            "likes": "4333",
            "categoryId": "sweet",
            "strength": "strong",
            "mixDescription": "Интересное сочетание свежей мяты и сладкого шкоолада в выпечке не оставляет равнодушным никого. Почему бы не использовать такой микс в шише?Наш вариант крепкий, не курите на голодный желудок 😉.",
            "mixImg": "https://кальян.рф/wp-content/uploads/2016/11/myatno-shokoladnyy-tabak-v-kalian.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Tangiers",
                    "sort": "Chocolate Mint"
                },
                {
                    "brand": "D-mini",
                    "sort": "Перечная мята"
                },
                {
                    "brand": "Darkside",
                    "sort": "Supernova"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "2",
            "mixName": "Имбирный коктейль",
            "likes": "1740",
            "categoryId": "sour",
            "strength": "middle",
            "mixDescription": "Ярко-кислый микс с послевкусием вишни. Классический кислый микс, который поправит любое настроение.",
            "mixImg": "https://ru.inshaker.com/uploads/cocktail/hires/272/1536956226-Sour-Cherry__highres.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Afzal",
                    "sort": "Имбирный коктейль"
                },
                {
                    "brand": "Nakhla",
                    "sort": "Лимон"
                },
                {
                    "brand": "Afzal",
                    "sort": "Вишня"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "13",
            "mixName": "Vanilla Cola",
            "likes": "173",
            "categoryId": "sweet",
            "strength": "middle",
            "mixDescription": "Помните какой ажиотаж вызвала ванильная кока-кола в свое время? Напиток буквально сметали с магазинных прилавков. Предлагаем вспомнить вкус прошлого.",
            "mixImg": "https://кальян.рф/wp-content/uploads/2016/05/sladkie-vkusy-kaljanov.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Serbetli",
                    "sort": "Кола"
                },
                {
                    "brand": "Al Fackher",
                    "sort": "Ванильный таба"
                },
                {
                    "brand": "Daily Hooka",
                    "sort": "Сливки"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "8",
            "mixName": "Ice Lemon",
            "likes": "443",
            "categoryId": "sour",
            "strength": "strong",
            "mixDescription": "Ярко-кислый вкус, советуем всем, кто хочет действительно кислого аромата.",
            "mixImg": "https://www.bigjuiceuk.co.uk/img/p/9/1/91.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Serbetli",
                    "sort": "Ice Lemon"
                },
                {
                    "brand": "Darkside",
                    "sort": "Green Beam"
                },
                {
                    "brand": "Daily Hookah",
                    "sort": "Клюквиум"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "9",
            "mixName": "Банан в шоколаде",
            "likes": "137",
            "categoryId": "sweet",
            "strength": "light",
            "mixDescription": "Частенько хочется побаловаться сладким, но скоро лето и нужно беречь фигуру. Да, даже парням 😉Тем, кто любит кальян не стоит переживать — дымный может заменить любимые сладости и десерты без ущерба для вашей талии.",
            "mixImg": "https://кальян.рф/wp-content/uploads/2016/05/sladkij-tabak-kaljana.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Serbetli",
                    "sort": "Банан"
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
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "1",
            "mixName": "Клюква-Грейпфрут",
            "likes": "170",
            "categoryId": "sour",
            "strength": "middle",
            "mixDescription": "Кислый вкус клюквы с небольшой горчинкой корки грейпфрута. Не так давно вышел новый вкус Афзала - грейпфрут, в числе других 9 вкусов. Спешите попробовать их в миксах.",
            "mixImg": "https://st.depositphotos.com/1976935/2107/i/950/depositphotos_21075833-stock-photo-background-of-heap-fresh-red.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Afzal",
                    "sort": "Грейпфрут"
                },
                {
                    "brand": "Daily Hooka",
                    "sort": "Клюквиум"
                },
                {
                    "brand": "Afzal",
                    "sort": "Клюква"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "6",
            "mixName": "Мармелданые дольки",
            "likes": "43",
            "categoryId": "sour",
            "strength": "light",
            "mixDescription": "Ярко-кислый вкус, советуем всем, кто хочет действительно кислого аромата.",
            "mixImg": "https://images.ua.prom.st/781624864_w640_h640_130_12.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Serbetli",
                    "sort": "Мармелданые дольки"
                },
                {
                    "brand": "Daily Hookah",
                    "sort": "Лимоний"
                },
                {
                    "brand": "Afzal",
                    "sort": "Имбирный коктейль"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "0",
            "mixName": "Цитрусовый",
            "likes": "17",
            "categoryId": "sour",
            "strength": "middle",
            "mixDescription": "Нужно взбодриться, проснуться или зарядиться энергией для новых свершений? Аромат лимона, апельсина и грейпфрута непременно пробудит активность и поднимет настроение.",
            "mixImg": "https://infohookah.ru/wp-content/uploads/2017/12/680035-citrus-8fcd7.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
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
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "5",
            "mixName": "Мохито",
            "likes": "1733",
            "categoryId": "sour",
            "strength": "strong",
            "mixDescription": "Кисло-свежий общий вкус, манго чувствуется на выдохе.",
            "mixImg": "http://sushi-town.com.ua/wp-content/uploads/2017/10/%D0%9C%D0%BE%D1%85%D0%B8%D1%82%D0%BE-600x600.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Nakhla",
                    "sort": "Мохито"
                },
                {
                    "brand": "Darkside",
                    "sort": "Redberry"
                },
                {
                    "brand": "Darkside",
                    "sort": "Mango Lassi"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "4",
            "mixName": "Лимон",
            "likes": "1773",
            "categoryId": "sour",
            "strength": "middle",
            "mixDescription": "Кислый микс с мандариновым привкусом.",
            "mixImg": "https://www.almanaturals.net/sites/default/files/product-images/lemon.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Nakhla",
                    "sort": "Лимон"
                },
                {
                    "brand": "Daily Hooka",
                    "sort": "Танжериниус"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "19",
            "mixName": "Ямайка",
            "likes": "137",
            "categoryId": "mint",
            "strength": "light",
            "mixDescription": "Как освежиться в летнюю жару кальянчиком? Думаете, не получится – ошибаетесь! Специально для любителей летнего релакса в компании друзей и, конечно, кальяна. Приятного расслабления!",
            "mixImg": "https://samozames.com.ua/image/cache/catalog/statya/lime-320x320.jpgg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Serbetli",
                    "sort": "Перечная мята"
                },
                {
                    "brand": "Serbetli",
                    "sort": "Двойное яблоко"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "7",
            "mixName": "Code Red",
            "likes": "433",
            "categoryId": "sour",
            "strength": "middle",
            "mixDescription": "Ярко-кислый вкус, советуем всем, кто хочет действительно кислого аромата.",
            "mixImg": "http://www.menu.ck.ua/wp-content/uploads/cosmopolitan.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Serbetli",
                    "sort": "Code Red"
                },
                {
                    "brand": "Nakhla",
                    "sort": "Космополитен"
                },
                {
                    "brand": "Serbetli",
                    "sort": "Lime Lychee"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "11",
            "mixName": "Мороженое с фруктами",
            "likes": "1740",
            "categoryId": "sweet",
            "strength": "light",
            "mixDescription": "Микс простой, но очень приятный.",
            "mixImg": "https://кальян.рф/wp-content/uploads/2016/05/kislo-sladkij-kaljan.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Al Ajamy",
                    "sort": "Ice kiwi lemon"
                },
                {
                    "brand": "Nakhla",
                    "sort": "Малина"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "3",
            "mixName": "Вишня",
            "likes": "1770",
            "categoryId": "sour",
            "strength": "middle",
            "mixDescription": "Кисло-сладкий микс с послевкусием табачного листа и кислинки Мимона.",
            "mixImg": "https://edaplus.info/food_pictures/cherry.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Танжирс",
                    "sort": "Mimon"
                },
                {
                    "brand": "Nakhla",
                    "sort": "Вишня"
                },
                {
                    "brand": "Afzal",
                    "sort": "Вишня"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "20",
            "mixName": "Тик Так",
            "likes": "1370",
            "categoryId": "mint",
            "strength": "middle",
            "mixDescription": "Как освежиться в летнюю жару кальянчиком? Думаете, не получится – ошибаетесь! Специально для любителей летнего релакса в компании друзей и, конечно, кальяна. Легкого понимания!",
            "mixImg": "https://irmag.ru/media/cache/catalog_element_popup/uploads/files/2018/07/06/766bd678b85cb9828a58e100d7b60e274545e15d.jpeg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Social Smoke",
                    "sort": "Перечная мята"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "21",
            "mixName": "Современный эстет",
            "likes": "1730",
            "categoryId": "mint",
            "strength": "light",
            "mixDescription": "Как освежиться в летнюю жару кальянчиком? Думаете, не получится – ошибаетесь! Специально для любителей летнего релакса в компании друзей и, конечно, кальяна. Благородных мыслей!",
            "mixImg": "https://madeser.com.ua/1542-thickbox_default/al-fakher-dva-yabloka-i-myata-50-g.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Al Ajamy",
                    "sort": "Перечная мята"
                },
                {
                    "brand": "Nakhla",
                    "sort": "Александрийское яблоко"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "12",
            "mixName": "Сладкое наслаждение",
            "likes": "10",
            "categoryId": "sweet",
            "strength": "middle",
            "mixDescription": "Фруктовый десерт, который не уступает в сладости выпечке.",
            "mixImg": "https://кальян.рф/wp-content/uploads/2016/05/kislo-sladkij-miks-kaljana.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Al Fakher",
                    "sort": "Виноград"
                },
                {
                    "brand": "Al Fakher",
                    "sort": "Лесные ягоды"
                },
                {
                    "brand": "Al Fakher",
                    "sort": "Клубника"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "17",
            "mixName": "Шоколадное мороженое с базиликом",
            "likes": "4343",
            "categoryId": "sweet",
            "strength": "light",
            "mixDescription": "Микс придуман известным кальянным блогером Давой Дымом, понравится ли он вам?",
            "mixImg": "https://кальян.рф/wp-content/uploads/2016/11/sladkyi-miks-ot-dava-dym-1.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Darkside",
                    "sort": "Basil Blast"
                },
                {
                    "brand": "Darkside",
                    "sort": "Dark Icecream"
                },
                {
                    "brand": "Darkside",
                    "sort": "Supernova"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "10",
            "mixName": "Рождественские сладости",
            "likes": "170",
            "categoryId": "sweet",
            "strength": "middle",
            "mixDescription": "Неповторимое сочетание корицы, кардамона, вишневой косточки и цитруса. Запах зимних праздников!",
            "mixImg": "https://кальян.рф/wp-content/uploads/2016/05/sladkie-vkusy-tabaka-kaljana-1068x601.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Social Smoke",
                    "sort": "Ящик Пандоры"
                },
                {
                    "brand": "Tangiers",
                    "sort": "Ololiuqui"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "15",
            "mixName": "Кофейный чизкейк",
            "likes": "433",
            "categoryId": "sweet",
            "strength": "light",
            "mixDescription": "Изысканный десерт для гурманов подают не в каждом ресторане.",
            "mixImg": "https://images.ua.prom.st/781624864_w640_h640_130_12.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Adalya",
                    "sort": "Ice Coffee"
                },
                {
                    "brand": "Adalya",
                    "sort": "Wind of Amazon"
                },
                {
                    "brand": "Serbetli",
                    "sort": "Cotton Candy"
                }
            ],
            "restaurantId": "0"
        },
        {
            "filling": "water",
            "mixId": "14",
            "mixName": "Французский макарон",
            "likes": "133",
            "categoryId": "sweet",
            "strength": "strong",
            "mixDescription": "Пирожные, которые покорили мир, теперь в вашем кальяне 😉.",
            "mixImg": "https://кальян.рф/wp-content/uploads/2016/11/macaron-desert-vkys-kaliana.jpg",
            "hookahBowl": "clay",
            "tabacсo": [
                {
                    "brand": "Darkside",
                    "sort": "French Macaroon"
                },
                {
                    "brand": "Nakhla",
                    "sort": "Лимон"
                }
            ],
            "restaurantId": "0"
        }
    ]
    }