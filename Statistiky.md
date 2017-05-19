## Modul Statistiky
* filtrování dle data od-do, typu akce (prohlížení, generování PDF, tisk, všechny akce) a viditelnosti (veřejné, neveřejné, všechny)
* k filtru se vybírá z následujích reportů - dle modelu, autorů nebo jazyků
* reporty se nedají kombinovat, lze vybrat pouze jeden report
* při výběru reportu dle modelu je nutné každý model generovat zvlášť
* výsledky je možné zobrazit v grafu nebo ve vygenerovaném CSV či XML dokumentu, který bude obsahovat seznam uuid a počty prováděných akcí v zadaném období

## Přístup ke Statistikám
* přihlásit se v Krameriovi jako administrátor s právem generovat statistiky
* zvolit nabídku “Více…”
* poté zvolit možnost “Statistiky...”

## Nastavení Statistik
* v konfiguračním souboru Krameria (data/kramerius/configuration.properties) lze nastavit filtrování IP adres, které ve statistikách nechceme
  * příklad nastavení: statistics.ipaddress=193.113.155.102
* v případě filtrování více IP adres lze použít oddělovací znak |

## Další info
* Do stastistik jsou zahrnuty i akce provedené přes API Krameria (weboví a mobilní klienti).
* Prohlížení dokumentu znamená otevření dokumentu alespoň na jedné straně. Doba, kdy je prohlížení více stran stejného dokumentu počítáno jako jedna akce prohlížení, je závislá na http session, která je nastavena v tomcatu CATALINA_BASE/conf/web.xml.    
  * Pokud dojde request na Krameria pro získání IMG_FULL obrázku nebo získání deskriptoru pro deepzoom, zaznamená se dotazovaná strana a celá cesta směrem nahoru (monografie, část periodika, periodikum atd..).  V případě, že je pořizován report, dochází k seskupování dle http session (je identifikován konkrétní uživatel) a dle modelu.  
  * Příklad: Pokud se uživatel podívá na dvě různé stránky monografie a je generován report pro monografii, bude zaznamenán pouze jeden přístup pro monografii. Pokud je generován report pro strany, bude zaznamenán přístup pro dvě různé stránky. Pokud si ale uživatel otevřel nové okno browseru (např. v anonymním režimu) a prohlédne si dvě stejné stránky monografie, bude to vyhodnoceno jako nový uživatel. Tedy ta monografie bude mít dva přístupy (od dvou různých uživatelů) a report pro stránky bude vypadat tak, ze obě stránky budou mít dva přístupy.
* Ve statistikách prohlížení nejsou zahrnuty neveřejné dokumenty, které se nezobrazí (není načten obrázek IMG_FULL).

## Jak získat počet zobrazených/prohlížených digitálních dokumentů za rok (roční výkaz)
1. V konfiguračním souboru Krameria nastavit filtrování IP adres, které ve statistikách nechceme (např. zaměstnanecká síť knihovny).
2. V modulu Statistiky zadat: datum - 1.1.-31.12., akce - prohlížení, viditelnost - všechny, report dle modelu - výběr konkrétního typu dokumentu (nezapočítávat stránky a další modely, které nejsou samostatnými jednotkami v rámci katalogu knihovny), poté vygenerovat XML nebo CSV dokument.
3. Po vygenerování všech modelů sečíst počty prohlížení jednotlivých dokumentů v rámci každého modelu/typu dokumentu.
4. Následně sečíst celkové počty pro jednotlivé typy dokumentů.

Výsledné číslo se rovná počtu všech akcí prohlížení v zadaném období a je možné ho použít v ročním výkazu pro knihovny (Počet zobrazených (stažených) digitálních dokumentů).

Úskalí: Výběr typů dokumentů pro roční výkaz se odvíjí od toho, jak knihovna eviduje výpůjčky, jaké části dokumentů mají čárový kód atp. (např. je periodikum na jednom čárovém kódu nebo se skládá z více ročníků, které mají čárový kód, a ty jsou vedeny jako výpůjčka?). Kvůli jednotnosti bude nutné se shodnout na modelech, které budou knihovny do statistik započítávat. 