#POC - Installation process

#Úvod

Článek popisuje instalaci systému kramerius pro repositáře Jackrabbit  a Fedora 4 repo. Nejedná se o plnou implementaci ale 
pouze o Proof of Concept viz ...  


#Instalace repositářů

## Fedora 4

1) Je třeba si stáhnout standalone verzi repositáře fedora 4. Ta je dostupná zde: 
https://github.com/fcrepo4/fcrepo4/releases/download/fcrepo-4.7.0/fcrepo-webapp-4.7.0-jetty-console.jar

2) Spustit repozitář příkazem `java -jar  fcrepo-webapp-4.7.0-jetty-console.jar` a nastavit port na `18080`. 

  * Pokud chcete provozovat repositář na jiném portu, je třeba změnit standardní nastavení. To je vidět zde: 
	https://github.com/ceskaexpedice/kramerius/blob/POC/common/src/main/java/res/configuration.properties#L3-L23  

## Jackrabbit

1) Stáhněte si standalone verzi repositáře jackrabbit:  
http://apache.miloslavbrada.cz/jackrabbit/2.12.5/jackrabbit-standalone-2.12.5.jar

2) Vyvtořte prázdný repositář například spuštěním a zastavením repositáře. 

3) Zkopírujte soubory [ng_reg.properties] (https://github.com/ceskaexpedice/kramerius/blob/POC/installation/repositories/jackrabbit/ns_reg.properties)
  do adresáře  `<jackrabbit_repo>/repository/napespaces`. 
  
4) Zkopírujte soubory [custom_nodetypes.xml] (https://github.com/ceskaexpedice/kramerius/blob/POC/installation/repositories/jackrabbit/custom_nodetypes.xml)
  do adresáře  `<jackrabbit_repo>/repository/nodetypes`

5) Spustěte repositář příkazem  java -jar jackrabbit-standalone-2.12.5.jar -p 18080 -r <repo_folder>


#Instalace indexu (SOLR)

## Kramerius - core

## Processing - core


#Instalace tomcatu 

## Fedora 4 - messaging application 

## Search application 
