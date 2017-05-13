# Statistiky
## Modul Statistiky
* filtrování dle data od-do, typu akce (prohlížení, generování PDF, tisk, všechny akce) a viditelnosti (veřejné, neveřejné, všechny)
* k filtru se vybírá z následujích reportů - dle modelu, autorů nebo jazyků
* reporty se nedají kombinovat, lze vybrat pouze jeden report
* při výběru reportu dle modelu je nutné každý model generovat zvlášť 
* výsledky je možné zobrazit v grafu nebo ve vygenerovaném CSV či XML dokumentu, který bude obsahovat seznam uuid a počty prováděných akcí v zadaném období 
* statistiky jsou počítány na stránky (ne na dokumenty)

## Přístup ke Statistikám 
* přihlásit se v Krameriovi jako administrátor s právem generovat statistiky
* zvolit nabídku “Více…”
* poté zvolit možnost “Statistiky...”

## Nastavení Statistik
* v konfiguračním souboru Krameria lze nastavit filtrování IP adres, které ve statistikách nechceme (např. zaměstnanecká síť knihovny)
* (bude dodán konkrétnější popis)

## Jak získat počet zobrazených/prohlížených digitálních dokumentů za rok (roční výkaz)
1. V konfiguračním souboru Krameria nastavit filtrování IP adres, které ve statistikách nechceme (např. zaměstnanecká síť knihovny). 
2. V modulu Statistiky zadat: datum - 1.1.-31.12., akce - prohlížení, viditelnost - všechny, report dle modelu - výběr konkrétního typu dokumentu (nezapočítávat stránky a další modely, které nejsou samostatnými jednotkami v rámci katalogu knihovny), poté vygenerovat XML nebo CSV dokument.
3. Po vygenerování všech modelů sečíst počty prohlížení jednotlivých dokumentů v rámci každého modelu/typu dokumentu.
4. Následně sečíst celkové počty pro jednotlivé typy dokumentů.
 
Výsledné číslo se rovná počtu všech akcí prohlížení v zadaném období a je možné ho použít v ročním výkazu pro knihovny (Počet zobrazených (stažených) digitálních dokumentů).

Úskalí: výběr typů dokumentů pro roční výkaz se odvíjí od toho, jak knihovna eviduje výpůjčky, jaké části dokumentů mají čárový kód atp. (např. je periodikum na jednom čárovém kódu nebo se skládá z více ročníků, které mají čárový kód, a ty jsou vedeny jako výpůjčka?). Toto je ještě potřeba dořešit.

* Do statistik jsou zahrnuty jak dokumenty prohlížené vícekrát, tak dokumenty prohlížené pouze jednou. Prohlížení dokumentu znamená otevření dokumentu alespoň na jedné straně.
* Nejsou zahrnuty neveřejné dokumenty, které se nezobrazí např. mimo budovu knihovny (pokud není načten obrázek img_full).
* Do statistik jsou zahrnuty i akce provedené přes API Krameria (tedy přes webové a mobilní klienty).



