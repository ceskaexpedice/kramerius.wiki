Poskytuje přístup k datům pro koncové klienty. Je přítomné pod následujícím kontextetem: 

```
 ~/search/api/client/v7.0/*
```

- [UsersResource API](#informace-o-uzivateli)
- [ItemsResource API](#informace-o-titulupidu)
- [SearchResource API](#vyhledávání-a-přístup-do-solru)


## Informace o uživateli

```
 ~/search/api/client/v7.0/user*
```


Zdroj umožňuje získat informace: 
* o uživateli
* o rolích, které má přidělené, 
* o licencích, které může využívat při získávání dokumentů
* o chráněných atributech získaných z federace
* o chráněných akcích, které může použít

### Základní informace o uživateli

Základní informace o uživateli je možno získat pomocí volání

```
 GET  ~/search/api/client/v7.0/user
```
Dotaz pomocí curl příkazu:

```bash
curl --location 'https://k7.inovatika.dev/search/api/client/v7.0/user' 
```

Parametry dotazu:
| Parametr             | Význam                                                                                          | Povinný
|----------------------|-------------------------------------------------------------------------------------------------|---------|
| `sessionAttributes`  | true, false, missing - parametr určuje, zda má vracet informace o tokenu a atributech uživatele |         |



Výsledek u nepřihlášeného uživatele bude vypadat následovně: 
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

Pokud se přihlásíme a získáme [JWT token](OAUTH2-API-v7), pak výstup může vypadat následovně: 
 
```bash

curl --location 'https://k7.inovatika.dev/search/api/client/v7.0/user' \
--header 'Authorization: Bearer abcdefghijklmn....'
```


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


## Přihlášení uživatele

Umožnuje klienta přesměrovat na aktivní keycloak přihlášení

```
 GET  ~/search/api/client/v7.0/user/auth/login
```

CURL verze 
```bash
curl --location 'https://k7.inovatika.dev/search/api/client/v7.0/user/auth/login' 
```

Parametry dotazu:
| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `redirect_uri`  | Redirekt URI po úspěšném přihlášení                                                                                  |    ✅   |
| `type`          | Typ přihlášení, nyní je podporované přihlášení přes federaci(**eduid**), formulář(**form**) nebo kombinované (**all**). Viz Issue [1066](https://github.com/ceskaexpedice/kramerius/issues/1066#issuecomment-2141323292)          | 


## Odhlášení uživatele

Umožnuje odhlásit klienta z keycloaku i z jádra krameria

```
 GET  ~/search/api/client/v7.0/user/auth/logout
```

CURL verze 
```bash
curl --location 'https://k7.inovatika.dev/search/api/client/v7.0/user/auth/logout' 
```

Parametry dotazu:
| Parametr        | Význam                                                                                                               |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| `redirect_uri`  | Redirekt URI po úspěšném odhlášení                                                                                  | 


## Získání tokenu

Umožňuje získat access token. 

```
 GET  ~/search/api/client/v7.0/user/auth/token?code=xxxx
```
Parametry dotazu:
| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `code`          | Parametr pro získání tokenu                                                                                          |    ✅ 
| `redirect_uri`  | Redirekt URI po úspěšném odhlášení                                                                                   | 


## Získání informací po povolených akcích

Umožňuje získat informace o [akcích](https://github.com/ceskaexpedice/kramerius/blob/master/shared/common/src/main/java/cz/incad/kramerius/security/SecuredActions.java) na které má uživatel právo. 

```
 GET  ~/search/api/client/v7.0/user/actions?pid=uuid:1
```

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
Parametry dotazu:

| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `pid`           | Identifikátor objektu. V přípdadě nezadání parametru se automaticky počítá s pidem `uuid:1` - celý repozitář         |         |



## Informace o titulu/pidu 

```
 ~/search/api/client/v7.0/items*
```
Umožňuje získat základní info o titulu potřebné pro zobrazení. 


### Kontrola existence PIDu

```
HEAD  ~/search/api/client/v7.0/items/<pid>
```






## Vyhledávání a přístup do solru

***

## Info resource
