Článek popisuje použítí API pro systém kramerius. Popis je platný k verzi 7.0.35. 

Kramerius obsahuje Restové API, které umožňuje všechny operace nad systémem. Standardně je dostupné na nainstalovaném serveru pod kontextem: 

`search/search/<cathegory>/v7.0/<endpoints>`.  

API je strukturováno do následujících kategorií

1. `search/search/client/v7.0/<endpoints>`
<details>
Klientské API. Je primárně určeno pro získávání a zobrazování dat pro koncové klienty ([Web klient](https://github.com/ceskaexpedice/kramerius-web-client), (mobilní klient) [https://play.google.com/store/apps/details?id=cz.mzk.kramerius.app], atd..)
</details>

2. `search/search/admin/v7.0/<endpoints>` 
<details>Administrační API. Je koncipované jako pomocné API pro administraci repozitáře, indexu, sbírek, titulů, licencí atd.. </details>

3. `search/search/cdk/v7.0/<endpoints>`
<details>API pro podporu ČDK. Umožňuje přístup k serveru ČDK. </details>

4. `search/search/harvest/v7.0/<endpoints>` 
<details>API pro obecnou podporu OAI a sklízení metadat.</details>


Jednotlivé části API mohou podléhat autorizaci, počítá se s tím, že 