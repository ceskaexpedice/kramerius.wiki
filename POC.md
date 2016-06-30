#Fedora 4 - Prooof of concept
[[_TOC_]]

#Úvod
Důvodem sepsání tohoto článku je nutnost přechodu na novější repositář pro ukládání bibliografických objektů. Buď zcela jiný nebo novější verzi repositáře Fedora 4.

Tento článek popisuje možný způsob migrace na repositář Fedora commons 4.

#Fedora 3
Základním problémem migrace je reprezentace dat. Starší verze fedory byla postavena nad digitálním objektem, který je reprezentovaný pomocí FOXML. Popis modelu je vidět v následujícím popisu: 

[[Datový model|Data]]

O zobrazení digitálního objektu se staraly dvě komponenty. První byl samotný repositář, druhý pak SOLR index (který poskytoval funkcionalitu vyhledávání případně umožňoval získat data, které je časově obtížné z repositáře získat). 


#Fedora 4
Nová verze fedory je postavena na principu [Linkded data platform](https://www.w3.org/TR/ldp/#ldpc). Základními prvkem je LDP Resource. V našem případě je  
 ketrý může být konkretizován jako RDF Contanier nebo ......

Tohoto je využito k reprezentaci objektu, který v nové verzi fedory může vypadat následovně: 
<Container>
 <Non-RDF resource DC>
 <Non-RDF resouce BIBLIO_MODS>
 <Non-RDF resource BIBLIO_MODS>
 <Non-RDF resource RELS-EXT>

Důležitým aspektem zde je fakt, že samotný RELS-EXT, který drží vazby mezi objekty, je zde uložen jako standardní datastream. (Tak tomu ostatně bylo u i fedory 3). S Bude tedy zaručeno "stejné" nakládání s objektem jako bylo u dřívější verze fedory.



##Uložení dat v repositáři

Data v repositáři je možno organizovat různým způsobem. Na první pohled se nabízí dvě možnosti:
 1. Organizace na základě pidu a struktury - Každý rodič bude mít pod sebou své děti.
..* <parent PID> / <child PID>
 2. Organizace na základě pidu - Data budou organizována pouze podle svého PIDu
..*   	

V POC jsme se drželi první možnosti a to hlavně z důvodu snadého adresování objektu. Pro získání objektu postačí pouze jeho PID. Stejně tomu bylo i u fedory ve verzi 3.

##Podpora redirect streamů
Dále je možno předpokládat, že v některých případech bude nutnost mít data uložena jinde a repositář bude obsahovat pouze odkaz na data. Takové případy by měl 
V některých instancích Krameria se používá možnosti mít pouze url ukazující na 
Oai provider je podporován jako externí aplikace. Zatím nebylo vyzkoušeno.


##Implementace komunikace s fedorou 
Komunikaci s repozitářem zajišťuje objekt FedoraAccess. Ten se stará o všechny typy volání (datové nebo získání metadat). Podpora nového repositáře tedy bude spočívat pouze v reimplementaci tohoto objektu.

##Realizace proof of concept
V rámci POC byl vytvořen importní modul, který importuje ve formátu FOXML do nového repositáře. Pod větví POC byla vytvořena implementace, která umí číst data z nového repositáře přičemž předpokládá, že v indexu SOLR jsou již zaindexovaná. 


##Podpora redirect streamů
V některých instancích Krameria se používá možnosti mít pouze url ukazující na 
Oai provider je podporován jako externí aplikace. Zatím nebylo vyzkoušeno.


# Fedora 4 - externí závislosti

#Podpora triple store
Proof of concept počítá s možností vyhnout se triple store indexu úplně, nicméně možnost využít externí triple store index a způsob instalace je popsán zde:
https://wiki.duraspace.org/display/FEDORA4x/External+Triplestore 

#Podpora SOLR idexu
SOLR index je podporován. Možný způsob implementace je vidět zde:
https://wiki.duraspace.org/display/FEDORA4x/Solr+Indexing+Quick+Guide

#OAI provider
Oai provider je podporován jako externí aplikace. Zatím nebylo vyzkoušeno.




#Odkazy

https://wiki.duraspace.org/display/FEDORA4x/The+Fedora+4+object+model

https://wiki.duraspace.org/display/FEDORA4x/Solr+Indexing+Quick+Guide
https://wiki.duraspace.org/display/FEDORA4x/External+Triplestore

https://wiki.duraspace.org/display/FEDORA451/Concept+Mapping+-+Fedora+3+to+4

https://wiki.duraspace.org/display/FEDORA451/Linked+Data+Platform

https://wiki.duraspace.org/display/FEDORA451/Glossary#Glossary-Datastream



#Rychlost repositáře
Oai provider je podporován jako externí aplikace. Zatím nebylo vyzkoušeno.

Pro komunikaci mezi systemem kramerius a fedorou je vytvoren objekt FedoraAccess, ktery obsahuje metody pro ziskani dat a metadat. 
Integrace fc4 repo spociva v implementaci noveho rozhrani, ktere umi komunikovat s novou fedorou. 

Pro komunikaci mezi systemem kramerius a fedorou je vytvoren objekt FedoraAccess, ktery obsahuje metody pro ziskani dat a metadat. 
Integrace fc4 repo spociva v implementaci noveho rozhrani, ktere umi komunikovat s novou fedorou. 

 doporucuji organizovat jenom na zaklade identifikatoru objektu. Tak aby identifikator bylo to jedine, co je potreba k ziskani objektu.

Na následujících stranách je možno 
Tento zpusob reprezentace je mozno nejhladsim zpusobem premapovat na nasledujici : 
Nehladsi prechod umozni mapovani vsech fedora objektu na objekt typu container a datastreamu na jeho deti, ktere jsou typu Non-RDF resource. Reprezentace pak bude vypadat nejak nasledovne


Přenesení dat pak v tomto konceptu spočívá v reprezentaci objektu 
který poskytoval inforamce, které by 
Zobrazeni v systemu kramerius souvisi na dvou komponentach. V prvni rade se jedna o repozitar, kde kramerius ocekava objekt obsahujici patricne datastreamy a SOLR index, ktery doplnuje funkcionalitu u moznosti hledani, pripadne ziskavani typu vazeb, ktere nejsou podchyceny v FOXML objektu (jedna se o vazby typu child -> parent). 


Každý objekt musí obsahovat nekolik datastreamů:
<Objekt>
	<datastream DC>
	<datastream BIBLIO_MODS>
	<datastream RELS-EXT>


Práva systému Kramerius 4  jsou na rozdíl od bibliografických dat ukládána v servisní 
databázi postgres, ve stejném tabulkovém prostoru jako například tabulky pro správu 
procesů. Datový model zobrazený formou UML diagramu tříd vypadá následovně:


