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

Příklad výstupu
```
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
}
```



