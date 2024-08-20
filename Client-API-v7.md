Poskytuje přístup k datům pro koncové klienty. Je přítomné pod následujícím kontextetem: 

```
 ~/search/api/client/v7.0/*
```

## Informace o uživateli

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

```
curl --location 'https://k7.inovatika.dev/search/api/client/v7.0/user' 
```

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


Klíče u výstupu mají následující význam: 
| Klíč           | Typ         | Popis                                      |
|----------------|-------------|--------------------------------------------|
| `uid`          | String      | Identifikátor uživatele                    |
| `authenticated`| Boolean     | Indikátor, zda je uživatel autentizován    |
| `licenses`     | Array       | Pole obsahující licence připojené k uživateli |
| `session`      | Object      | Objekt obsahující informace o sezení  |
| `roles`        | Array       | Pole obsahující role uživatele  |


Pokud se přihlásíme, získáme JWT Token, mů


