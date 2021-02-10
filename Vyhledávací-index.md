Popis aktuální podoby schématu: [Google spreadsheet](https://docs.google.com/spreadsheets/d/1DoDnSIGPqPnYbb0U2RSNLKm9eAY2FQNimJyTPeQsC2A/edit#gid=0)

# Přehled verzí a změn
## Verze 1 (ve vývoji) ##

### Změny ###
 * přidáno pole pro verzi, 
   * všechny nově (plně) zaindexované dokumenty budou mít hodnotu pole nastavenou na 1
   * číslo verze bude dostupné přes API (/api/client/v6.0/...)
 * přidáno pole pro evidenci probíhajících celkových indexací (jen pro účely indexace)

## Verze 0 ##
Nultá verze, ještě neobsahuje informaci o verzi indexu.

Schéma: [https://github.com/ceskaexpedice/kramerius/blob/indexer/search-index/src/main/resources/solr_core/solr7x/search/conf/managed-schema](https://github.com/ceskaexpedice/kramerius/blob/indexer/search-index/src/main/resources/solr_core/solr7x/search/conf/managed-schema)

Testy: [https://github.com/ceskaexpedice/kramerius/tree/indexer/search-index/src/test/resources/xmlTests](https://github.com/ceskaexpedice/kramerius/tree/indexer/search-index/src/test/resources/xmlTests)

