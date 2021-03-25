# Aprobované verze pro zpřístupňování NDK-DNNT: 

Popis verzí a historie verzí aprobovaných NK ČR pro provoz vlastní digitálni knihovny s licencí pro DNNT:

## Produkce

Minimální verze:
1. [Kramerius 5.4.6-dnnt](https://github.com/ceskaexpedice/kramerius/releases/tag/5.4.6-dnnt), release: 3.11.2020, aprobace 3.11.2020

## Testy

1. Právě probíhá: [Kramerius 5.4.8-dnnt](https://github.com/ceskaexpedice/kramerius/releases/tag/5.4.8-dnnt), release: 1.3.2021

## Legacy

1. [Kramerius 5.4.7-dnnt](https://github.com/ceskaexpedice/kramerius/releases/tag/5.4.7-dnnt), release: 29.1.2021, test
1. [Kramerius 5.4.5-dnnt](https://github.com/ceskaexpedice/kramerius/releases/tag/5.4.5-dnnt), release: 18.1.2019, aprobace 1.4.2019, platnost: 3.11.2020
1. [Kramerius 5.4.3-dnnt](https://github.com/ceskaexpedice/kramerius/releases/tag/5.4.3-dnnt) (beta), release: 18.1.2019, aprobace 1.4.2019

## Informace a podmínky provozu

### Administrativní registrace

- nahlášení provozních kontaktů (Jmeno, Prijmeni, mail, telefon) na adresu dnnt-registrace@nkp.cz
  - Administrativní kontakt
  - Technický správce 1 a 2 (Kramerius + Service Provider)
  - Obsahový správce

### Povinné - vedení Statistics.log

1. V souvislosti s provozováním DK s DNNT nebo COVID **je nutné** z **aprobované verze** generovat interní statistiky počtu užití jednotlivých stránek jednotlivými přihlášenými uživateli
1. V tomcatu je to podmíněno nastavením rozšíření loggera v conf/logging.properties s názvem [kramerius.access](https://github.com/ceskaexpedice/kramerius/blob/dnnt/installation/elk/tomcat/conf/logging.properties#L16-L31)
1. Takto tvořené logy dle citovaného nastavení se objevují samostatně jako denní _statistics.YYYY-MM-DD_  a obsahují [nezbytné údaje](https://github.com/ceskaexpedice/kramerius/wiki/DNNT#logov%C3%A1n%C3%AD) pro rozúčtování kolektivních licencí 
1. Tyto statistiky je nutné zabezpečit a uchovávat po dobu 1 roku ode dne vzniku
1. V součastnosti do mergu verzí jenom aprobované verze umožňují generování statistik - specifických logů
1. Statistiky musí být ošetřeny pro sdělení potřeb vykazování anonymizací
1. Obecní informace k statistikám a spůsobu jejich nastavení:
    1. [Logování](https://github.com/ceskaexpedice/kramerius/wiki/DNNT#logov%C3%A1n%C3%AD)
    1. [DNNT](https://github.com/ceskaexpedice/kramerius/wiki/DNNT#roz%C5%A1%C3%AD%C5%99en%C3%AD-logov%C3%A1n%C3%AD)

_Poznámka_: Bez zavedení příznaku pro licence v rámci setu děl (viz níže) se nedají cíleně specificky spřístupňovat a nejsou odlišené v statistikách jinak než na základě příznaku private

### Nepovinné - Označování licence děl
_Zatím dobrovolné_ pro označování **značek**-> povinnost nastane od připravované aprobované verze 5.5 merge
_Všechna díla, mimořádne spřístupňovaná na základě kolektivních licencí budou muset být označena tzv. licenčním labelem, rsp. značkou_


1. Díla pro takovéto označení jsou vybrána do seznamu UUID (co řádek to kořenové UUID nebo jenom UUID nejvyššího uzlu)
1. Předpokladem je [zavést rozšírené schéma SOLR](https://github.com/ceskaexpedice/kramerius/wiki/DNNT#%C3%9Aprava-solr-sch%C3%A9matu) 
1. Spuštění procesu přidělování značky, rsp. licence nad tituly je řízeno v rámci [Administrátorského rozhraní](https://github.com/ceskaexpedice/kramerius/wiki/DNNT#p%C5%99id%C4%9Blov%C3%A1n%C3%AD-dnnt-p%C5%99%C3%ADznak%C5%AF-a-zna%C4%8Dek) nebo [API jádra](https://github.com/ceskaexpedice/kramerius/wiki/DNNT#procesy-ozna%C4%8Dov%C3%A1n%C3%AD-p%C5%99es-api-z-p%C5%99%C3%ADkazov%C3%A9-%C5%99%C3%A1dky)
1. Povinná nomeklatura značek pro kolektivní licence:
 - `dnntt` - pro díla dostupné na terminálu
 - `dnnto` - pro díla dostupné online a na terminálu
 - `covid` - pro díla jinak nedostupná, dočasné nastavení pro specifickou licenci do 30.6.2021 NDK 



## Rozcestník dokumentace - Wiki

1. [Nastavení labelů, práva](https://github.com/ceskaexpedice/kramerius/wiki/DNNT)
1. [Systém oprávnění](https://github.com/ceskaexpedice/kramerius/wiki/Prava)
