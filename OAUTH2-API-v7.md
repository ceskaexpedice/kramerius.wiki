## Bezpečnost, autentizace a autorizace

Autorizace a autenizace je realizována pomocí protokolu Oauth2. Klient/browser, který se chce autentizovat nejdříve pošle request na jádro krameria na endpoint `~/search/api/client/v7.0/user/login`. Ten ho přesměruje na aktuální keycloak, kde se uživatel autentizuje jedním s podporovaných typů přihlášení (formulář, shibboleth federace,  facebook, google, atd..), následně je přesměrován na konfigurovanou adresu s parametrem `code`. Pomocí parametru je klient/browser schopen získat Access token.  Poté access token používá ve všech voláních na jádro. 

Diagram získání JWT tokenu:

```mermaid
sequenceDiagram
    participant Uživatel
    participant Klient
    participant Jádro
    participant Keycloak

    Uživatel->>Klient: Požadavek na přihlášení
    Klient->>Jádro: Požadavek na autentizaci
    Jádro->>Klient: Přesměrování na Keycloak
    Klient->>Keycloak: Dotaz na Keycloak
    Keycloak->>Klient: Odpověď z Keycloaku - formulář s možnostmi přihlášení
    Uživatel->>Keycloak: Zadání přihlašovacích údajů
    Keycloak-->>Uživatel: Přesměrování zpět na Klient s code parametrem
    Uživatel->>Klient: Předání code parametru
    Klient->>Jádro: Požadavek na token s code parametrem
    Jádro-->>Klient: Odpověď s tokenem
    Klient-->>Uživatel: Přístup k tokenu
```


* Okdkaz na práva - práva v K7
* Sekvence diagram přístupu k tokenu
* Keycloak - nastavení a přístupy
* EDuid federace 
* DNNT 
