# REST API v systému Kramerius

Popis je platný k verzi 7.0.35 a vyšší. 

Kramerius obsahuje REST API, které umožňuje všechny operace nad systémem. Standardně je dostupné na nainstalovaném serveru pod kontextem: `~/search/<category>/v7.0/<endpoints>`.  

## [[Klientské API|Client-API-v7]]
Primárně určeno pro získávání a zobrazování dat pro koncové klienty ([Web klient](https://github.com/ceskaexpedice/kramerius-web-client), [mobilní-klient](https://play.google.com/store/apps/details?id=cz.mzk.kramerius.app), atd..)

API je strukturováno do následujících kategorií:

1. [[Klientské API|Client-API-v7]]
>
>Je primárně určeno pro získávání a zobrazování dat pro koncové klienty ([Web klient](https://github.com/ceskaexpedice/kramerius-web-client), [mobilní-klient](https://play.google.com/store/apps/details?id=cz.mzk.kramerius.app), atd..)
<details>
[[Odkaz na klientské API|Client-API-v7]]<br>
[[Autentizace a získání tokenu|Security-API-v7]]
</details>

2. **Administrační API -** `search/search/admin/v7.0/<endpoints>` 
>Je koncipované jako pomocné API pro administraci repozitáře, indexu, sbírek, titulů, licencí atd...
>Využívá se přdevším v [administrační aplikaci krameria](https://github.com/ceskaexpedice/kramerius-admin-client).
<details>
[[Odkaz na Administrační API|Admin-API-v7]]<br>
[[Autentizace a získání tokenu|Security-API-v7]]
</details>


3. **API poskytující podporu pro ČDK -** `search/search/cdk/v7.0/<endpoints>`
>API pro podporu ČDK. Umožňuje přístup k serveru ČDK, atd.. 

4. **Harvest API -** - `search/search/harvest/v7.0/<endpoints>` 
>API pro obecnou podporu OAI a sklízení metadat.

<details>
[[Odkaz na Harvest API|Harvest-API-v7]]<br>
[[Autentizace a získání tokenu|Security-API-v7]]
</details>


***

### Bezpečnost

Jednotlivé části API mohou podléhat autorizaci, ta je zařízena pomocí přdávání JWT tokenu v hlavčce dotazu. Pokud dotaz neobsahuje hlavičku, jádro krameria bere dotazujícího jako nepříhlášeného uživatele. 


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

