#Client API
<wiki:toc max_depth="1" />


#POZNÁMKA
Pracovní dokument. Vše co je napsáno níže se může v průběhu prací měnit! 

#O článku
Stručný pracovní popis klientského API. 

#Cíl
Cílem je vytvořit ucelené API, pomocí kterého je možno vytvářet nové alternativní klienty pro systém K4. API by mělo pokrývat veškerou funkcionalitu klientské části, případně část část administrace. 

Implementačně se vychází z [RemoteAPI] a to je obohacováno o nové zdroje nesoucí informace o zobrazovaných titulech. Standardním formátem je JSON, při získávání xml metadat (mods, dc) pak xml. 

První implementace samostatneho klienta pracujici nad timto api se predpoklada pro system CDK. (cdk-test.lib.cas.cz) 


#Části

#Čistě klientská část

##ItemResource
Nese informace o zobrazovaném titulu. 

Příklad použítí:

`GET http://localhost:8080/search/api/v5.0/item/<pid>`

Příklad výstupu:
```
{
    // pid zobrazovaneho titulu		
    "pid": "uuid:ef065970-8137-11e0-85ae-000d606f5dc6",
    // zobrazovany model	
    "model": "page",
    // handle URL - persistentni adresa	
    "handle": {
        "href": "http://localhost:8080/search/handle/uuid:ef065970-8137-11e0-85ae-000d606f5dc6"
    },
    // titulek zobrazovanych dat 	
    "title": [
        1
    ],
    // korenovy titul
    "root_title": "Dějiny a současnost",
    // pid korenoveho titulu
    "root_pid": "uuid:045b1250-7e47-11e0-add1-000d606f5dc6",

    // Detaily pro zobrazeni - > viz detaily	
    "details": [
        "[1]"
    ],

    // cesta (pripadne cesty) pro 
    "context": [
        [
            {
                "pid": "uuid:045b1250-7e47-11e0-add1-000d606f5dc6",
                "model": "periodical"
            },
            {
                "pid": "uuid:f7e50720-80b6-11e0-9ec7-000d606f5dc6",
                "model": "periodicalvolume"
            },
            {
                "pid": "uuid:91214030-80bb-11e0-b482-000d606f5dc6",
                "model": "periodicalitem"
            },
            {
                "pid": "uuid:ef065970-8137-11e0-85ae-000d606f5dc6",
                "model": "page"
            }
        ]
    ],
    "datanode": true
}
```
##Získání dětí

Získat všechny děti lze následujícím příkazem:

`GET http://localhost:8080/search/api/v5.0/item/<pid>/children`

Výstup:
```
[
    {
        "pid": "uuid:ef065970-8137-11e0-85ae-000d606f5dc6",
        "model": "page",
        "handle": {
            "href": "http://localhost:8080/search/handle/uuid:ef065970-8137-11e0-85ae-000d606f5dc6"
        },
        "title": [
            1
        ],
        "root_title": "Dějiny a současnost",
        "root_pid": "uuid:045b1250-7e47-11e0-add1-000d606f5dc6",
     	"details": [
            "[1] \n                        ##TitlePage"
        ],
        "context": [
            [
                {
                    "pid": "uuid:045b1250-7e47-11e0-add1-000d606f5dc6",
                    "model": "periodical"
                },
                {
                    "pid": "uuid:f7e50720-80b6-11e0-9ec7-000d606f5dc6",
                    "model": "periodicalvolume"
                },
                {
                    "pid": "uuid:91214030-80bb-11e0-b482-000d606f5dc6",
                    "model": "periodicalitem"
                },
                {
                    "pid": "uuid:ef065970-8137-11e0-85ae-000d606f5dc6",
                    "model": "page"
                }
            ]
        ],
        "datanode": false
    },
....
```

##Získání sourozenců
Získání sourozenců vypadá následovně:

`GET http://localhost:8080/search/api/v5.0/item/<pid>/siblings`


Výstup:
```
[
    {
        "path": [
            {
                "pid": "uuid:045b1250-7e47-11e0-add1-000d606f5dc6",
                "model": "periodical",
                "handle": {
                    "href": "http://localhost:8080/search/handle/uuid:045b1250-7e47-11e0-add1-000d606f5dc6"
                },
                "title": "Dějiny a současnost",
                "root_title": "Dějiny a současnost",
                "root_pid": "uuid:045b1250-7e47-11e0-add1-000d606f5dc6",
                "details": [],
                "context": [
                    [
                        {
                            "pid": "uuid:045b1250-7e47-11e0-add1-000d606f5dc6",
                            "model": "periodical"
                        }
                    ]
                ],
                "datanode": false
            },
            {
                "pid": "uuid:f7e50720-80b6-11e0-9ec7-000d606f5dc6",
                "model": "periodicalvolume",
                "handle": {
                    "href": "http://localhost:8080/search/handle/uuid:f7e50720-80b6-11e0-9ec7-000d606f5dc6"
                },
                "title": "33",
                "root_title": "Dějiny a současnost",
                "root_pid": "uuid:045b1250-7e47-11e0-add1-000d606f5dc6",
                "details": [
                    "2011##33"
                ],
                "context": [
                    [
                        {
                            "pid": "uuid:045b1250-7e47-11e0-add1-000d606f5dc6",
                            "model": "periodical"
                        },
                        {
                            "pid": "uuid:f7e50720-80b6-11e0-9ec7-000d606f5dc6",
                            "model": "periodicalvolume"
                        }
                    ]
                ],
                "datanode": false
            },
            {
                "pid": "uuid:91214030-80bb-11e0-b482-000d606f5dc6",
                "model": "periodicalitem",
                "handle": {
                    "href": "http://localhost:8080/search/handle/uuid:91214030-80bb-11e0-b482-000d606f5dc6"
                },
                "title": "3",
                "root_title": "Dějiny a současnost",
                "root_pid": "uuid:045b1250-7e47-11e0-add1-000d606f5dc6",
                "details": [
                    "Dějiny a současnost####2011##3"
                ],
                "context": [
                    [
                        {
                            "pid": "uuid:045b1250-7e47-11e0-add1-000d606f5dc6",
                            "model": "periodical"
                        },
                        {
                            "pid": "uuid:f7e50720-80b6-11e0-9ec7-000d606f5dc6",
                            "model": "periodicalvolume"
                        },
                        {
                            "pid": "uuid:91214030-80bb-11e0-b482-000d606f5dc6",
                            "model": "periodicalitem"
                        }
                    ]
                ],
                "datanode": false
            }
        ],
        "siblings": [
            {
                "pid": "uuid:91214030-80bb-11e0-b482-000d606f5dc6",
                "model": "periodicalitem",
                "handle": {
                    "href": "http://localhost:8080/search/handle/uuid:91214030-80bb-11e0-b482-000d606f5dc6"
                },
                "title": "3",
                "root_title": "Dějiny a současnost",
                "root_pid": "uuid:045b1250-7e47-11e0-add1-000d606f5dc6",
                "details": [
                    "Dějiny a současnost####2011##3"
                ],
                "context": [
                    [
                        {
                            "pid": "uuid:045b1250-7e47-11e0-add1-000d606f5dc6",
                            "model": "periodical"
                        },
                        {
                            "pid": "uuid:f7e50720-80b6-11e0-9ec7-000d606f5dc6",
                            "model": "periodicalvolume"
                        },
                        {
                            "pid": "uuid:91214030-80bb-11e0-b482-000d606f5dc6",
                            "model": "periodicalitem"
                        }
                    ]
                ],
                "datanode": true,
		// deffinuje vybrany uzel
                "selected": true
            }
        ]
    }
]
```
Poznámka: Výstupem je pole objektů. Každý z nich obsahuje klíč `path`, tam je definovaná cesta k uzlu, a klíč `siblings`. Zde jsou samotní sourozenci požadovaného objektu.  Zprávu nejlépe popíšu příkladem: Mějme objekt typu stránka, která je součástí periodika a zároveň součástí článku. V tomto případě by výsledný json obsahoval pole o dvou objektech. První by reprezentoval sourozence pro článek, druhý pro výtisk periodika.  
  




