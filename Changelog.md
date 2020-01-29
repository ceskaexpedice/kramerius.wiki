# Přehled změn v jednotlivých verzích

# Kramerius
Probíhají práce na K7 - ([Kramerius 7 Akubra instalace a konfigurace] (https://github.com/ceskaexpedice/kramerius/wiki/Kramerius-7-Akubra-instalace-a-konfigurace))

# Proof of concpept version -  ([f38914b](https://github.com/ceskaexpedice/kramerius/releases/tag/POC))

**Experimentální testovací** release. Release je určen pouze pro demonstraci přechodu ne některý z následujících repozitářů 
* Java content repository - jackrabbit
* Fedora commons verze 4

**! Testovací  realease - NENÍ URČEN PRO PRODUKČNÍ PROSTŘEDÍ !** 

Dokumentace přechodu: 
[zde](https://github.com/ceskaexpedice/kramerius/wiki/POC) a [zde](https://github.com/ceskaexpedice/kramerius/wiki/POC_install)


# 5.3.6 -  ([0b61b02](https://github.com/ceskaexpedice/kramerius/releases/tag/5.3.6))

Přehled změn a řešené issues:
* Podpora třídění virtuálních sbírek. Souvisí s issue #409  
    - V administračním rozhraní řízeno konfigurační proměnnou `search.collection.sort=ASC | DESC | OFF`
    - V API podporováno dodatečným parameterem dotazu `sort` 
* Podpora náhledů a velkých obrázků. Souvisí s issue #408  
    - V administračním rozhraní řízeno konfigurační proměnnou `search.collection.thumbs=true | false`


# 5.3.5 -  ([9a939cb](https://github.com/ceskaexpedice/kramerius/releases/tag/5.3.5))

Přehled změn a řešené issues: 
* Práva - nový filtr, který umožní nastavovat práva dle modelu - souvisí s Issue [406](https://github.com/ceskaexpedice/kramerius/issues/406#issuecomment-231060892)
* Podpora práv pro virtuální sbírky. Issue [471](https://github.com/ceskaexpedice/kramerius/issues/471) a Issue [234](https://github.com/ceskaexpedice/kramerius/issues/234)
   Viz: [Dokumentace práv](https://github.com/ceskaexpedice/kramerius/wiki/Prava)
* Přechod na novou verzi SOLRu a lepší podpora češtiny. Issue [458](https://github.com/ceskaexpedice/kramerius/issues/458). 
   Viz: [Dokumentace](https://github.com/ceskaexpedice/kramerius/wiki/P%C5%99echod-na-novou-verzi-SOLR) 



# 5.3.4 - ([669c3f4](https://github.com/ceskaexpedice/kramerius/releases/tag/5.3.4))

Řešené issues a přehled změn:
 * Nová komponenenta PDFBox - souvisí s issues [#431](https://github.com/ceskaexpedice/kramerius/issues/431) a  [#414](https://github.com/ceskaexpedice/kramerius/issues/414) 
 * Zobrazeni pdf dokumentů, zejména PDF článků 
 * Nový OAI provider  - bližší informace [zde](https://github.com/ceskaexpedice/kramerius/tree/master/installation/oai)
 * Změna distribučního balíčku issue [#441](https://github.com/ceskaexpedice/kramerius/issues/441)
    


# 5.3.3 - 1Q16 ([9e9b779](https://github.com/ceskaexpedice/kramerius/releases/tag/5.3.3))
Řešené issues:

  * [#403](../issues/403) - Změna hesla - Nyní je požadováno původní heslo.
  * [#406](../issues/406) - Znemožnění tisku u chráněných dokumentů. 
  * [#405](../issues/405) - Shibboleth autentizace pro API, klientskou aplikaci i administrátorskou aplikaci. 
  * [#400](../issues/400) [#369](../issues/369) - Oprava prohlížení PDF dokumentů. 
  * [#389](../issues/389) - Přidání do oblíbených. 
  * [#388](../issues/388) - Přihlašovací dialog a reakce na klávesu enter. 
  * [#363](../issues/363) - Tooltip u tlačítek. 
  * [#338](../issues/338) - Indexer - checkIntegrity a PDF dokumenty. 
  * [#316](../issues/316) - Proces změna viditelnosti. 
  * [#393](../issues/393) - Souhlas s cookie.

# 5.3.2 ([9efe698](https://github.com/ceskaexpedice/kramerius/releases/tag/5.3.2))
Řešené issues:

 * [#333](../issues/333) - ukládání virtuálních sbírek
 * [#335](../issues/335) - výběr stránek při generování pdf
 * [#318](../issues/318) - rychlost nějžádanějších 
 * [#332](../issues/332) - klient a https
 * [#309](../issues/309) - uživatelský účet a diakritika
 * [#341](../issues/341) - API a problémy se synchronizací při konkurentním přístupu
 * [#342](../issues/342) - klient a Volání search api a typ dokumentu
 * [#254](../issues/254) - Oprava třídění
 * [#207](../issues/207) - Oprava řazení ve stromu
 * [#336](../issues/336) - Klient, persistentní URL
 * [#324](../issues/324) - API, JSON serializers and deserializers
 * [#319](../issues/319) - Buildování balíčků
 * [#109](../issues/109) - HTTP range u audio souborů
 * [#250](../issues/250) - HTTP range u audio souborů

# 5.2.0 ([bfc9bd7](https://github.com/ceskaexpedice/kramerius/releases/tag/5.2.0)) 
Řešené issues

* [#278](../issues/278) - odstranění vyskakovacích bublin s metadaty
* [#288](../issues/288) - ošetření dvoukliku u prihlížečky
* [#263](../issues/263) - změny ve výsledcích vyhledávání
* [#279](../issues/279) - změny v drobečkové navigaci
* [#286](../issues/286) - záložka informace
* [#290](../issues/290) - zavírání oken
* [#161](../issues/161) - změny v procházení
* [#291](../issues/291) - opravy ve scrollování
* [#284](../issues/284) - vyhledávání dle začátku slov
* [#162](../issues/162) - filtr dostupnosti
* [#269](../issues/269) - tlačítko na zrušní všech filtrů
* [#144](../issues/144) - oprava scrollování
* [#283](../issues/283) - procházení
* [#274](../issues/274) - změny ve virtuálních sbírkách
* [#271](../issues/271) - změny ve virtuálních sbírkách
* [#145](../issues/145) - tlačítko pro filtry
* [#276](../issues/276) - rušení filtrů
* [#275](../issues/275) - i18n
* [#297](../issues/297) - nové typy stran
* [#298](../issues/298) - oprava indexace

Změny na straně API.

Přidán nový resource umožňující generování PDF.

# 5.1.0 ([cbabe8a](https://github.com/ceskaexpedice/kramerius/releases/tag/v5.1.0))

Distribuční soubory jsou nyní rozděleny do 4 balíčků: 
  * Installation - se základními konfiguračními soubory pro fedoru, solr a OAI provider
  * Core - Hlavní aplikace K5 search.war s administrátorským GUI a sdílená knihovna autentizačního modulu, javadoc API
  * Client - Nová samostatná aplikace client.war, využívající nové API K5 pro aplikace pro koncové uživatele
  * Editors - Aktualizované verze editorů uživatelských účtů a pořadí částí dokumentů

Vyřešené problémy v hlavní aplikaci:
  * [#49](../issues/49)  Editor uživatelů - vytvoření uživatele bez vyplnění jména
  * [#50](../issues/50)  Vytvořená role v Editoru rolí nelze přiřadit uživateli v Editoru uživatelů
  * [#48](../issues/48)  Editor uživatelů - uživatelé se stejným loginem
  * [#51](../issues/51)  Přiřazení role při vytvoření uživatele
  * [#83](../issues/83)  Mapování modelů pro NDK
  * [#221](../issues/221)  API - audio datastreams secured
  * [#47](../issues/47)  Rights editor - mazani uzivatele
  * [#212](../issues/212)  Možnost vypnout kolapsování / zobrazení úrovní
  * [#213](../issues/213)  Změna formátu chybové hlášky
  * [#204](../issues/204)  Apostrof v URL 
  * [#203](../issues/203)  Doplnit podporu Fedora 3.8
  * [#202](../issues/202)  Chybějící údaje ve výsledcích vyhledávání uvnitř titulu
  * [#58](../issues/58)  Rozhozená stránka s výsledky vyhledávání u přihlášeného uživatele
  * [#187](../issues/187)  Odesílatel v e-mailu
  * [#142](../issues/142)  Rest api for android - policy filter a mimetype
  * [#135](../issues/135)  Filtrování procesů dle loginů
  * [#134](../issues/134)  API - obohacený feed
  * [#133](../issues/133)  Import METS balíčku bez přípony jp2

# 5.0.1 ([c38d30d](https://github.com/ceskaexpedice/kramerius/releases/tag/v5.0.1))

  * [#128](../issues/128)  Nesprávná výška elementu prohlížeče OpenLayers
  * [#121](../issues/121)  Nefunguje přecházení mezi stránkami vyhledanými uvnitř titulu
  * [#124](../issues/124)  V pásu ikon zobrazovat čísla stránek jako tooltip
  * [#125](../issues/125)  Duplikovat zaškrtávací políčka ve stromu dokumentu a pásu ikon
  * [#127](../issues/127)  Konvertor METS->K5 - automatické promazávání adresáře "convert-converted/"

# 5.0.0 ([039fbaa](https://github.com/ceskaexpedice/kramerius/releases/tag/v5.0.0))

  * doplněno REST API pro klientskou část  
  * [#87](../issues/87)  zobrazení textu s hledaným výrazem
  * [#89](../issues/89)  přetékjaící text ve výsledcích vyhledávání
  * [#102](../issues/102)  import METS NDK - názvy souborů info a mets
  * [#107](./issues/107)  spouštění indexace pro velkou dávku
  * [#112](../issues/112)  procesy - BATCH_STARTED & KILLED
  * [#113](../issues/113)  indexace dokumentů s cyklickými referencemi
  * [#103](../issues/103), [#43](../issues/43), [#115](../issues/115)  zdvojování náhledů z imageserveru
  * [#105](../issues/105)  problém ve funkci změna viditelnosti
  * [#104](../issues/104)  chyba u datastreamů s referencemi file:// 
  * [#101](../issues/101)  podpora Tomcat 8
  * [#100](../issues/100)  chyba v procesu pro mazání procesů
  * [#95](../issues/95)  zmenšování obrázku při přepnutí záložek
  * [#93](../issues/93)  problémy se zobrazením dokumentu s chybným streamem ALTO
  * [#90](../issues/90)  chyby v labels.properties


[Přehled změn ve vezi Kramerius 4](ChangelogK4)