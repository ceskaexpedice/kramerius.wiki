## Získání uživatelského seznamu 
Umožnuje získat [uživatelský seznam](https://github.com/ceskaexpedice/kramerius-web-client/wiki/U%C5%BEivatelsk%C3%A9-seznamy) titulů pro autentizované uživatele. Pro neautentizované vrací endpointy status 401

```
 GET  ~/client/v7.0/folders
```
<details>

_Dotaz nepožaduje žádné parametry._ <br>

Příklad odpovědi: 

```json
[
    {
        "name": "jmeno",
        "uuid": "2cdd2a8e-2e56-45d5-a50f-7423d74ce274",
        "itemsCount": 1,
        "users": [
            [
                {
                    "createdAt": "2024-02-08 14:38:30.874",
                    "userRole": "owner",
                    "userId": "xxx@mzk.cz"
                }
            ]
        ],
        "updatedAt": "2024-02-08 14:38:31.028612"
    },
    {
        "name": "K prezentaci",
        "uuid": "5c7e423f-ae3e-4b7c-9ce0-6536c879db34",
        "itemsCount": 13,
        "users": [
            [
                {
                    "createdAt": "2024-02-05 09:56:32.18",
                    "userRole": "follower",
                    "userId": "xxx@mzk.cz"
                },
                {
                    "createdAt": "2024-01-24 20:53:39.255",
                    "userRole": "owner",
                    "userId": "zzz@mzk.cz"
                }
            ]
        ],
        "updatedAt": "2024-02-07 16:12:07.719772"
    },
]
```

Význam jednotlivých klíčů: 


| **Klíč**        | **Popis**                                  | **Datový typ**           | 
|-----------------|--------------------------------------------|--------------------------|
| `name`          | Název uživatelského seznamu                | Řetězec                  | 
| `uuid`          | PID objektu                                | Řetězec                  | 
| `itemsCount`    | Počet položek v seuznami                   | Číslo                    | 
| `users`         | Seznam uživatelů a jejich role v seznamu (vlastník případně follower  | Pole objektů        |
| `createdAt`     | Datum a čas vytvoření uživatele                      |  Datum a čas v ISO formátu.                        |
| `userRole`      | Role uživatele v rámci objektu             | Řetězec                 | 
| `userId`        | ID uživatele                               | Řetězec                 | 
| `updatedAt`     | Datum a čas poslední aktualizace objektu   | Datum  a čas v ISO formátu.                 |                        |


Status:
</details>

## Vytvoření nového seznamu

Umožnuje vytvořit nový uživatelský seznam

```
 POST  ~/search/api/client/v7.0/folders
```
<details>

Dotaz očekává body paramter ve formátu json. Viz následující příklad: 

```json
{"name": "NovySeznam"} 
```

Příklad odpovědi: 
```json
{
    "name": "NovySeznam",
    "uuid": "b5d56622-8d1f-417f-a667-07bcf9547621",
    "itemsCount": 0,
    "users": [
        [
            {
                "createdAt": "2024-08-21 11:04:22.421",
                "userRole": "owner",
                "userId": "xxxx@mzk.cz"
            }
        ]
    ],
    "updatedAt": "2024-08-21 11:04:22.421"
}
```


Vytvořený seznam má automaticky přiděleného vlastníka uživatele, který požadavek poslal. Význam jednotlivých položek v odpovědi je stejný jako je uveden u předchozího příkladu. 



    {
        "name": "K prezentaci",
        "uuid": "5c7e423f-ae3e-4b7c-9ce0-6536c879db34",
        "itemsCount": 13,
        "users": [
            [
                {
                    "createdAt": "2024-02-05 09:56:32.18",
                    "userRole": "follower",
                    "userId": "xxx@mzk.cz"
                },
                {
                    "createdAt": "2024-01-24 20:53:39.255",
                    "userRole": "owner",
                    "userId": "zzz@mzk.cz"
                }
            ]
        ],
        "updatedAt": "2024-02-07 16:12:07.719772"
    },

Status:
</details>

## Získání tokenu

Umožňuje získat access token. 

```
 GET  ~/search/api/client/v7.0/user/auth/token
```

<details>

Query parametry:
| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `code`          | Parametr pro získání tokenu                                                                                          |    ✅ 
| `redirect_uri`  | Redirekt URI po úspěšném odhlášení                                                                                   | 

Status:
</details>

## Informace o uživateli
Poskytne informaci o uživateli přihlášeném pomocí [JWT token](OAUTH2-API-v7) nebo nepřihlášeném.
Umožňuje získat informace o: 

* uživateli
* rolích, které má přidělené, 
* licencích, které může využívat při získávání dokumentů
* chráněných atributech získaných z federace
* chráněných akcích, které může použít

```
 GET ~/search/api/client/v7.0/user
```
<details>


Query parametry:
| Parametr             | Význam                                                                                          | Povinný
|----------------------|-------------------------------------------------------------------------------------------------|---------|
| `sessionAttributes`  | true, false, missing - parametr určuje, zda má vracet informace o tokenu a atributech uživatele |         |

Dotaz pro nepřihlášeného uživatele:

```bash
curl --location 'https://k7.inovatika.dev/search/api/client/v7.0/user' 
```

Odpověď: 
```json
{
  "uid": "not_logged",
  "authenticated": false,
  "licenses": [
  ],
  "session": {

  },
  "roles": [
    "common_users"
  ]
}
```


Dotaz pro přihlášeného uživatele: 
```bash

curl --location 'https://k7.inovatika.dev/search/api/client/v7.0/user?sessionAttributes=true' \
--header 'Authorization: Bearer abcdefghijklmn....'
```

Odpověď: 

```json
{
    "uid": "1185@mzk.cz",
    "authenticated": true,
    "licenses": [
        "mzk_public-muo",
        "mzk_public-contract",
        "public",
        "dnnto"
    ],
    "session": {
        "eduPersonEntitlement": "urn:mace:dir:entitlement:common-lib-terms",
        "eduPersonScopedAffiliation": "[member@neco.cz]",
        "token_id": "xxxxxxx",
        "displayName": "Jan Jan",
        "expiration_time": "1724159862",
        "eduPersonPrincipalName": "xxx@neco.cz",
        "eduPersonUniqueId": "xxxx@neco.cz",
        "expires_in": "10801",
        "preffered_user_name": "204f1520147d1ac0de3f78b0ac6c2f19bebcca65c6146548d7aa3216106051fb._6ad3c10d03e0fee55dc0f3c69414f0a3b342fd646d",
        "email": "xxx@neco.cz",
        "authentication_time": "1724149061"
    },
    "roles": [
        "common_users",
        "default-roles-kramerius",
        "dnnt_users",
        "offline_access",
        "uma_authorization"
    ],
    "name": "Jan Jan",
    "email": "xxx@neco.cz"
}
```

Klíče u výstupu mají následující význam: 
| Klíč           | Typ         | Popis                                      |
|----------------|-------------|--------------------------------------------|
| `uid`          | String      | Identifikátor uživatele                    |
| `authenticated`| Boolean     | Indikátor, zda je uživatel autentizován    |
| `licenses`     | Array       | Pole obsahující licence připojené k uživateli |
| `session`      | Object      | Objekt obsahující informace o sezení - atributy, expirace tokenu, čas autentizace, atd..   |
| `roles`        | Array       | Pole obsahující role uživatele  |

Status:
</details>

## Informace o povolených akcích

Umožňuje získat informace o [akcích](https://github.com/ceskaexpedice/kramerius/blob/master/shared/common/src/main/java/cz/incad/kramerius/security/SecuredActions.java) na které má uživatel právo. 

```
 GET  ~/search/api/client/v7.0/user/actions
```
<details>
Query parametry:

| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `pid`           | Identifikátor objektu. V přípdadě nezadání parametru se automaticky počítá s pidem `uuid:1` - celý repozitář         |         |

Příklad výstupu: 
```json

{
    "actions": [
        "a_read",
        "a_pdf_read",
        "a_delete",
        "a_process_edit",
        "a_process_read",
        "a_owner_process_edit",
        "a_index",
        "a_rebuild_processing_index",
        "a_import",
        "a_set_accessibility",
        "a_statistics",
        "a_statistics_edit",
        "a_export_replications",
        "a_import_replications",
        "a_rights_edit",
        "a_criteria_read",
        "a_collections_read",
        "a_collections_edit",
        "a_able_tobe_part_of_collections",
        "a_generate_nkplogs",
        "a_roles_edit",
        "a_admin_read"
    ]
}
```

Status:
</details>
