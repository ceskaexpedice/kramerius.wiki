# REST API v systému Kramerius

Popis je platný k verzi 7.0.35 a vyšší. 

Kramerius obsahuje REST API, které umožňuje všechny operace nad systémem. Standardně je dostupné na nainstalovaném serveru pod kontextem: `~/search/<category>/v7.0/<endpoints>`.  

## [[Klientské API|Client-API-v7]]
Primárně určeno pro získávání a zobrazování dat pro koncové klienty ([Web klient](https://github.com/ceskaexpedice/kramerius-web-client), [mobilní-klient](https://play.google.com/store/apps/details?id=cz.mzk.kramerius.app), atd..)

## [[Administrační API|Admin-API-v7]]
Je koncipované jako pomocné API pro administraci repozitáře, indexu, sbírek, titulů, licencí atd... Využívá se přdevším v [administrační aplikaci krameria](https://github.com/ceskaexpedice/kramerius-admin-client).


## [[API poskytující podporu pro ČDK|Admin-API-v7]] 
API pro podporu ČDK. Umožňuje přístup k serveru ČDK, atd.. 


## [[Harvest API|Harvest-API-v7]]
API pro obecnou podporu OAI a sklízení metadat.

***

## [[Bezpečnost|OAUTH2-API-v7]]

Jednotlivé části API mohou podléhat autorizaci, ta je zařízena pomocí protokolu OAUTH2 a předáváním JWT tokenu mezi klientem a jádrem krameria. Jádro je připojeno na server keycloak a je schopno token dekódovat, zjistit role a atributy a na základě nich pak získat oprávnění. 


```mermaid
sequenceDiagram
    participant Uživatel
    participant Klient
    participant JádroKrameria
    participant Keycloak

    Uživatel->>Klient: Požadavek na přihlášení
    Klient->>JádroKrameria: Požadavek na autentizaci
    JádroKrameria->>Keycloak: Přesměrování na Keycloak
    Uživatel->>Keycloak: Zadání přihlašovacích údajů
    Keycloak-->>Uživatel: Přesměrování zpět na Klient s ID parametrem
    Uživatel->>Klient: Předání ID parametru
    Klient->>JádroKrameria: Požadavek na token s ID parametrem
    JádroKrameria-->>Klient: Odpověď s tokenem
    Klient-->>Uživatel: Přístup k tokenu

