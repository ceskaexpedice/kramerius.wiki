# Úvod

Článek popisuje instalaci systému kramerius pro repositář Fedora commons 4 repository. 

# Instalace repositáře
1. Doporučujeme si stáhnout standalone [fedora 4] (https://github.com/fcrepo4/fcrepo4/releases/download/fcrepo-4.7.4/fcrepo-webapp-4.7.4-jetty-console.jar). 
2. Spustit repozitář příkazem `java -jar  fcrepo-webapp-4.7.0-jetty-console.jar --port 18080 --headless`. 
  * Pokud chcete provozovat repositář na jiném portu, je třeba změnit standardní [nastavení](https://github.com/ceskaexpedice/kramerius/blob/fcrepo4/shared/common/src/main/java/res/configuration.properties#L6).

# Instalace indexu (SOLR)
1. Stáhněte si poslední verzi vyhledávacího enginu [solr] (http://mirror.hosting90.cz/apache/lucene/solr/7.1.0/solr-7.1.0.tgz). 
2. Spustěte příkazem  `<solr_home>/bin/solr start`
