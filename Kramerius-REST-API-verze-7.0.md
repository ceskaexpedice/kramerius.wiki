# REST API v systému Kramerius

Popis je platný k verzi 7.0.35 a vyšší. 

Kramerius obsahuje REST API, které umožňuje všechny operace nad systémem. Standardně je dostupné na nainstalovaném serveru pod kontextem: `~/search/api/*`.  


## [[Klientské API|Klientské-API]]
Primárně určeno pro získávání a zobrazování dat pro koncové klienty ([Web klient](https://github.com/ceskaexpedice/kramerius-web-client), [mobilní-klient](https://play.google.com/store/apps/details?id=cz.mzk.kramerius.app), atd..)

## [[Administrační API|Admin-API-v7]]
Je koncipované jako pomocné API pro administraci repozitáře, indexu, sbírek, titulů, licencí atd... Využívá se přdevším v [administrační aplikaci krameria](https://github.com/ceskaexpedice/kramerius-admin-client).



## [[Harvest API|Harvest-API-v7]]
API pro obecnou podporu OAI a sklízení metadat.

***

## [[Bezpečnost|OAUTH2-API-v7]]

Jednotlivé části API mohou podléhat autorizaci, ta je zařízena pomocí protokolu OAUTH2 a předáváním JWT tokenu mezi klientem a jádrem krameria. Jádro je připojeno na server keycloak a je schopno token dekódovat, zjistit role a atributy a na základě nich pak získat oprávnění. 

## Návratové kódy

| Kód       | Význam                                                                                                               |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| 200  | OK                                                                                  | 
| 201  | Objekt vytvořen                                                                                  | 
| 400  | Chybný formát dotazu, pid neodpovídá [regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25)                                                                                 | 
| 403  | Přístup není povolen                                                                                  | 
| 404  | Objekt nenalezen                                                                                  | 
| 406  | Neakceptovatelný požadavek                                                                                  | 

