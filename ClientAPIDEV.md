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
    "title": [ "1" ],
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
###Získání dětí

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

###Získání sourozenců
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
                "datanode": false,
		// definuje vybrany uzel
                "selected": true
            }
        ]
    }
]
```
Poznámka: Výstupem je pole objektů. Každý z nich obsahuje klíč `path`, tam je definovaná cesta k uzlu, a klíč `siblings` obsahující samotné sourozence požadovaného objektu.  Zprávu nejlépe popíšu příkladem: Mějme objekt typu stránka, která je součástí periodika a zároveň součástí článku. V tomto případě by výsledný json obsahoval pole o dvou objektech. První by reprezentoval sourozence pro článek, druhý pro výtisk periodika.  


###Získání dat
Data jsou uložena v datových streamech. Viz datový [model](https://github.com/ceskaexpedice/kramerius/wiki/Data). Seznam datových streamů lze získat následujícím:

`GET http://localhost:8080/search/api/v5.0/item/<pid>/streams`
  
Výstup: 
```
{
    "DC": {
        "label": "Dublin Core Record for this object",
        "mimeType": "text/xml"
    },
    "BIBLIO_MODS": {
        "label": "BIBLIO_MODS description of current object",
        "mimeType": "text/xml"
    }
}	
```

###Získání dat ze streamu

`GET http://localhost:8080/search/api/v5.0/item/<pid>/streams/<stream_id>`

Výstup bude odpovídat datům ze streamu (stejně tak i MIME-TYPE odpovědi). Nutno podotknout, že v tomto případě jsou aplikována práva a pokud klient chce získat 


###Získání obrazových streamů
Obrazové streamy lze krom výše uvedené postupu ještě získat následujícím: 

`GET http://localhost:8080/search/api/v5.0/item/full`
`GET http://localhost:8080/search/api/v5.0/item/preview`
`GET http://localhost:8080/search/api/v5.0/item/thumb`

Výsledkem jsou data ze streamů IMG_FULL, IMG_PREVIEW a IMG_THUMB. Na rozdíl od výše popsaného způsobu, tyto metody přesměrují na servlet, který umí projít strom a podat obrázek i pro objekt, který nenese data (nemá IMG_FULL, IMG_PREVIEW nebo IMG_THUMB).



##SearchResource
Zdroj pro vyhledávání. 

Ukázka dotazu: 

`GET http://localhost:8080/search/api/v5.0/search?q=*:*`

Výsledkem jsou data ze SOLRu formátované jako JSON. Zdroj akcetupe syntaxi SOLRU. Tedy prikaz 

Výstup je stejný jako u samotného SOLRU. Rozdíl může být v právech, pokud například je inexovaný datastream TEXT_OCR a jako takový je přítomný v indexu, pak , pokud tazatel nemá dostatečná práva, vrátí se mu JSON bez tohoto klíče.


##FeederResource
Slouží pro získávání informací  o nejoblíbenějších a nejnovějších titulech.

###Nejoblíbenější

Ukázka dotazu: 

`GET http://localhost:8080/search/api/v5.0/feed/mostdesirable`

Výstup:
```
{
    // odkaz na rss feed	
    "rss": "http://localhost:8080/search/inc/home/mostDesirables-rss.jsp",
    // samotna json data	
    "data": [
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
            "datumstr": "",
            "issn": "0862-6111",
            "datanode": false
        },
...
```

###Nejnovější

Ukázka dotazu: 

`GET http://localhost:8080/search/api/v5.0/feed/newest`

Výstup:
```
{
    "rss": "http://localhost:8080/search/inc/home/newest-rss.jsp",
    "data": [
        {
            "pid": "uuid:84f0c6c0-3c39-11e1-b83b-0013d398622b",
            "model": "monograph",
            "handle": {
                "href": "http://localhost:8080/search/handle/uuid:84f0c6c0-3c39-11e1-b83b-0013d398622b"
            },
            "title": "30 let hercem",
            "root_title": "30 let hercem",
            "root_pid": "uuid:84f0c6c0-3c39-11e1-b83b-0013d398622b",
            "details": [],
            "context": [
                [
                    {
                        "pid": "uuid:84f0c6c0-3c39-11e1-b83b-0013d398622b",
                        "model": "monograph"
                    }
                ]
            ],
            "datumstr": "1946",
            "issn": "",
            "datanode": false
        },
...
```

##ClientUserResource / Informace o uživateli
Pokud klientská aplikace využívá autentizovanou http session, případně dotaz obsahuje autentizační hlavičku, je možno získat informace o uživateli.

Příklad dotazu

`GET http://localhost:8080/search/api/v5.0/user`

Výstup: 

```
{
    "firstname": "kramerius",
    "surname": "admin",
    "loginname": "krameriusAdmin",
    "roles": [
        {
            "name": "k4_admins"
        },
        {
            "name": "common_users"
        }
    ]
}
```

Poznámka, tohoto dotazu lze i v klientských aplikacích využít pro ověření autentizačních údajů. Pokud jsou chybě zadané, výstup bude stejný jako kdyby autentizační hlavička úplně chyběla: 

```
{
    "firstname": "not_logged",
    "surname": "not_logged",
    "loginname": "not_logged",
    "roles": [
        {
            "name": "common_users"
        }
    ]
}
```
 

###Profil uživatele

Pro získání profilu uživatele slouží následující dotaz

`GET http://localhost:8080/search/api/v5.0/user/profile`

Výstup:

```
{
    "searchHistory": [
        {
            "url": "http://localhost:8080/search/r.jsp?offset=0&forProfile=facet&fq=document_type:%22monograph%22",
            "rss": "http://localhost:8080/search/r-rss.jsp?offset=0&forProfile=facet&fq=document_type:%22monograph%22",
            "fq": [
                "document_type:\"monograph\""
            ]
        },
	...
    ]
}
```

Pro uložení slouží stejná URL, používaná metoda je POST a obsah requestu je profil uživatele

Příklad:
`POST http://localhost:8080/search/api/v5.0/user/profile`


##VirtualCollectionResource / Informace o virtualní sbírce
Slouží k získání informací o virtuálních sbírkách

`GET http://localhost:8080/search/api/v5.0/vc`

Výstup:

```
[
    {
        "pid": "vc:f73dee31-ae76-4dbc-b7b9-d986df497596",
        "label": "vc:f73dee31-ae76-4dbc-b7b9-d986df497596",
        "canLeave": true,
        "descs": {
            "en": "ACADEMIA",
            "cs": "AKADEMIA"
        }
    }
]
```

#Administrační část
Tato část obsahuje zdroje, které vyžadují autorizaci a jsou chráněny právy.

##UsersResource / Administrace uživatelů

Umožňuje administraci uživatelů

###Seznam všech uživatelů 

`GET http://localhost:8080/search/api/v5.0/admin/users`

Výstup: 
```
[
    {
        "lname": "krameriusAdmin",
        "firstname": "kramerius",
        "surname": "admin",
        "id": 1,
        "roles": [
            {
                "name": "k4_admins",
                "id": 2
            }
        ]
    },

```

### Informace o konkrétním uživateli 

`GET http://localhost:8080/search/api/v5.0/admin/users/<id>`


Výstup: 
```
    {
        "lname": "krameriusAdmin",
        "firstname": "kramerius",
        "surname": "admin",
        "id": 1,
        "roles": [
            {
                "name": "k4_admins",
                "id": 2
            }
        ]
    }
```

### Vytvoření nového uživatele

`POST http://localhost:8080/search/api/v5.0/admin/users/`

Dotaz musí obsahovat data o uživateli obohacené o klíč `password`.

### Změna uživatele

`PUT http://localhost:8080/search/api/v5.0/admin/users/`

Dotaz musí obsahovat data o uživateli. Tímto způsobem je možno měnit klíče : `firstname`, `surname` a `roles`. Ostatní klíče měnit nejdou. 

### Smazání uživatele

`DELETE http://localhost:8080/search/api/v5.0/admin/users/<id>`

Výstupem je JSON reprezentující uživatele obohacený klíčem `deleted` nastaveným na příznak `true`.


##RolesResource / Administrace rolí

Podobný přístup jako u UsersResource


###Seznam všech rolí

`GET http://localhost:8080/search/api/v5.0/admin/roles`

Výstup :
```
[
    {
        "name": "k4_admins",
        "id": 2
    },
...
```

###Informace o konkrétní roli

`GET http://localhost:8080/search/api/v5.0/admin/roles/<id>`

Výstup :
```
{
    "name": "k4_admins",
    "id": 2
}
```

###Smazání konkrétní role

`DELETE http://localhost:8080/search/api/v5.0/admin/roles/<id>`

Výstupem je JSON reprezentující roli obohacený klíčem `deleted` nastaveným na příznak `true`.


##RightsResource / Administrace práv

##VirtualCollectionsResource / Administrace virtuálních sbírek

Zdroj umožňuje správu virtuálních sbírek. 

###Seznam všech virt. sbírek. 

`GET http://localhost:8080/search/api/v5.0/admin/vc`

Výstup je stejný jako u klientské části.

###Informace o konkrétní sbírce.

`GET http://localhost:8080/search/api/v5.0/admin/vc/<pid>`

Výstup je stejný jako u klientské části. 

Poznámka:  Virtuální sbírka je objekt v repositáři, lze na něj uplatnit dotazy stejné jako na položku item: 

`GET http://localhost:8080/search/api/v5.0/item/<pid>`
`GET http://localhost:8080/search/api/v5.0/item/<pid>/streams`
atd..

###Smazání virtuální sbírky

`DELETE http://localhost:8080/search/api/v5.0/admin/vc/<pid>`

Výstup je stejný jako u klientské části obohacený o klíč  `deleted` nastaveným na příznak `true`.


