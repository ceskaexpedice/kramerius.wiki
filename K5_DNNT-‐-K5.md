# Díla nedostupná na trhu 

**Podpora pro zapojování nových knihoven do DNNT u verze Kramerius 5 byla ze strany NK ukončena. Před podáním požadavku na zapojení prosím přejděte na Kramerius verze 7.**



Článek popisuje změny v systému Kramerius, které byly provedeny pro potřeby poskytování děl nedostupných na trhu, zkráceně DNNT.  
Popisovaná verze: **5.8.4.4**  
Minimální verze aprobovaná Národní knihovnou ČR pro zpřístupnění dokumentů v režimu DNNT: **5.8.4.4**
 
## DNNT značky, Úvod

DNNT díla jsou poskytována v různých licenčních režimech a každý režim je reprezentován samostantou licenční značkou - labelem. Licenční značky mají mezi sebou definovanou prioritu, která zaručuje pořadí vyhodnocování licencí. Dílo může mít navázáno na sebe více licencí, poskytnuto však může být pouze podle jedné z nich. 

V právech existuje vazba mezi rolí a licenční značkou, případně mezi rolí, seznamem ip adress a licenční značkou. Jinými slovy: Pokud je uživatel v dané roli, role je pravidlem svázána se licenční značkou a titul, na který se uživatel snaží dostat, má přířazenou licenci, je dílo poskytnuto. 

## Správce značek

Spravovat značky lze přes administrátorské rozhraní, položka `Editor labelů (značek) ...` 
 
![Menu labels](dnnt_images/dnnt_labels_manager_menu_57.PNG)
![Správce labels](dnnt_images/dnnt_labels_manager_57.PNG)

Sloupce v administraci zobrazují krom názvu, popisu a priority rovněž informaci zda je značka použita v právech a zda existuje v indexu dokument, který má přiřazenu danou licenci. 
 
*Poznámka: Pro import značek přiřazených krameriem 5.6 je ve správci dostupné tlačítko: `Importovat ze solru ... `*
![Download from solr](dnnt_images/dnnt_label_download_from_solr_57.PNG)


## Práva

Přístup je ošetřen pravidly: 

* `DNNT značka` - přiřazení licenční značky a role 
* `DNNT značka kombinovaná s ip filtrem`  - přiřazení licenční značky, role a seznamu ip adres, ze kterých může uživatel přijít. 

![Globální akce READ](dnnt_images/GlobalActions-read.PNG)
![Licenční značka](dnnt_images/dnnt_znacka_57.PNG)

![Licenční značka v kombinaci s IP filtrem ](dnnt_images/dnnt_znacka_ipfilter_57.PNG)

*Poznámka: Pravidla DNNT Flag umožňuje přistupovat ke všem DNNT dokumentům bez ohledu na přidělenou značku a ve verzi 5.7 je přítomný pouze z důvodu zpětné kompatibility* 

## Zákaz využití pdf pro konkrétní značku 

Je možno využít původní pravidlo, které omezuje přístup pro všechny díla poskytunty v režimu dnnt (bez ohledu na značku). Viz

![Globální akce READ](dnnt_images/GlobalActions-pdf.PNG)
![Omezení tisku](dnnt_images/pdf_dnnt.PNG)

Případně pokud chceme pouze výčet jednotlivých značek, slouží k tomu pravidlo "DNNT Značka pro PDF" 

![Omezení tisku pro konkrétní značky](dnnt_images/pdf_dnnt2.PNG)


## Logování

Přístupy ke konkrétním titulům jsou logovány do souboru samostatným loggerem a poté zpracovávány.  Logger má vyhrazené jméno `kramerius.access` a předpokládá se, že hlášky z tohoto loggeru boudou konfiguračně odděleny do samostatného souboru.     Konfigurace pro logování je možno najít [zde](https://github.com/ceskaexpedice/kramerius/blob/dnnt/installation/elk/tomcat/conf/logging.properties#L16-L27). 

Přehled logovaných informací:

 - **PID** - pid objektu který byl dotazován.  Může se jednat o obrázek případně o deskriptor obrázku pro zoomify prohlížečku. 
 - **remoteAddr** - Adresa ze které se byl poslán request
 - **username, email** - Pokud je přihlášený uživatel, vypisuje přihlašovací jméno a email. 
 - **rootTitle** - Titulek kořenového titulu.  
 - **dcTitle** - Titulek dotazované stránky.  
 - **date** - Datum přístupu.  
 - **rootPid**- PID hlavního dokumentu.   
 - **rootModel** - Model hlavního dokumentu.   
 - **pids_path** - Cesta kořene k zobrazené stránce - pidy
 - **models_path** - Cesta kořene k zobrazené stránce - modely
 - **dnnt** - DNNT příznak titulu
 - **providedByDnnt** - Poskytnuto pod DNNT režimem
 - **providedByLabel** - Poskytnuto pod konkrétní licenční značkou
 - **policy** - Příznak určuje zda titul je veřejný či nikoliv
 - **authors** - Autoři uvedení ve metadatech  - stream DC
 - **publishers** - Vydavatelé uvedení v metadatech  - stream DC
 - **publishedDate** - Datum vydání  

Jeden z možných scénářů jak zpracovávat a zobrazit výsledky je pomocí nástrojů ELK stacku. Pro demonstrační účely byl vytvořen konfigurační soubor logstash, který je ke stažení [zde](https://github.com/ceskaexpedice/kramerius/blob/dnnt/installation/elk/logstash/dnnt.yml).  

Ukázka logování: 

```json
{"date":"2021-01-28T22:53:03.427","dnnt-labels":"priznak-jedna","rootTitle":"Katalog výstavy čes. severovýchodu v Hořicích roku 1903","affilation":"staff@mzk.cz;member@mzk.cz;employee@mzk.cz","dcTitle":"[1a]","pid":"uuid:e74b568b-894c-4720-9b2d-48648ae365fe","rootPid":"uuid:9cd57b03-0797-4e8f-90cb-6987dd633034","mujadmin":"true","models_path":["/monograph/page"],"rootModel":"monograph","providedByDnnt":true,"organization":"MZK","publishers":["Nákladem Výstavního výboru"],"publishedDate":"1903","pids_path":["/uuid:9cd57b03-0797-4e8f-90cb-6987dd633034/uuid:e74b568b-894c-4720-9b2d-48648ae365fe"],"remoteAddr":"127.0.0.1","username":"_shibboleth__user@mzk.cz","dnnt":true,"policy":"private","authors":["Výstava českého severovýchodu (1903 : Hořice, Česko)"]}

```  

_** Poznámka: Logování bylo řešeno v issue [774](https://github.com/ceskaexpedice/kramerius/issues/774) **_ 

## Zpětné generování logů a statisky

### API pro výpis statistik

Byl vytvořen endpoint pro výpis statistik, který umožňuje krom standardních exportů (statistky dle modelů, autorů, jazyků, roční výkaz) vytvořit i export přístupových logů ve formátu pro NK. Způsob volání je následující:  

`GET http://<kramerius>/search/api/v5.0/admin/statistics/nkp/export?action=READ&dateFrom=<day>&dateTo=<day>&visibility=ALL&file=myoutput.txt`

kde význam parametrů je následující:
 * action - Typ akce. Pro výkaz pro NKP má smysl pouze READ. Další možnosti jsou PDF nebo PRINT
 * dateFrom - Povinný parametr. Den od kterého se má statistika generovat. Formát zápisu je `yyyy.MM.dd`. 
 * dateTo - Povinný parametr. Den do kterého se má statistika generovat. Formát zápisu je `yyyy.MM.dd`. 
 * visbility - Povinný parametr. Dostupnost díla. Možné parametry jsou `ALL | PUBLIC | PRIVATE`. V případě logů má smysl pouze hodnota `ALL` 
 * file - Název souboru. Pokud není uveden, použije defaultní název export.dat

Příklad volání pro generování statitistik v období mezi 12.4 do 14.4.2021
 
`http://localhost:8080/search/api/v5.0/admin/statistics/nkp/export?action=READ&dateFrom=2021.04.12&dateTo=2021.04.14&visibility=ALL&file=access-2021.04.14.txt`

Pro volání endpointu je nutno mít nastavení oprávnění `SHOW_STATISTICS`
  
### Proces pro generování přístupů 

viz též https://github.com/ceskaexpedice/kramerius/issues/975

V hlavním menu je nyní přístupný proces, který umožní vytvořit přístupové logy za určité období. 

![Položka v menu](dnnt_images/process_access_log_menu.PNG)
![Parametry procesu](dnnt_images/process_access_log.PNG)


Vstupní parametry procesu jsou následující: 

* **Datum od, Datum do**  - Rozmezí pro které se mají logy vygenerovat
* **Adresář pro logy**  - Adresář, kde se mají logy vygenerovat. Pro každý den jeden soubor. Název je složen z následujícího statistics-``<instituce``>-``<datum``>.log
* **Instituce**  - Instituce. Je součástí názvu log souborů. 
* **Anonymizovat pole**  - Pole, která mají být ve výsledném JSONu anonymizována. Jedná se o seznnam klíčů. Standardní hodnota je:  `username,session_eppn,dnnt_user,eduPersonUniqueId,affilation,`
 
Spuštění procesu pomocí curl:

```
curl -u user:pass -H "Content-Type: application/json" -d "{\"mapping\":{\"dateFrom\":\"2021.03.18\",\"dateTo\":\"2021.07.19\",\"folder\":\"/C:/Users/happy/eclipse\",\"institution\":\"institution\",\"anonymization\":\"none\",\"visibility\":\"all\"}}" -X POST http://localhost:8080/search/api/v4.6/processes?def=nkplogs
```

_** Poznámka: Vygenerované logy budou v rozsahu `datum_od > x < datum_do` -> Poslední vygenerovaný soubor bude den jeden den před `datum_do` **_

_** Poznámka: Pro automatizaci lze využít script dostupný na adrese: https://github.com/NLCR/NDK-conf/blob/main/tools/generateStats.sh **_



## Příznak dnnt, dnnt-labels a způsob uložení ve fedoře a v indexu 

Ve fedoře je příznak dnnt je ukládán v RELS-EXT kořenového titulu následujícím způsobem. 
```xml
<dnnt xmlns="http://www.nsdl.org/ontologies/relationships#">true</dnnt>
<dnnt-label xmlns="http://www.nsdl.org/ontologies/relationships#">covid</dnnt-label>

```
Do indexu se během reindexace propaguje do všech podúrovní až na úroveň stránek.  

## API 

Klientské api se rozšířilo o možnost získat informace o tom, zda požadovaný objekt má příznak dnnt a zda je stránka je přistup na stránku možný právě z tohoto důvodu.  Výstup z API může vypadat následovně: 

```json
{
        "providedByLabel":"priznak-jedna",
	"dnnt-labels": ["priznak-jedna","priznak-jedna"],
	"providedByDnnt": true,
	"dnnt": true,

	"datanode": false,
	"context": [
		[{
			"pid": "uuid:5035a48a-5e2e-486c-8127-2fa650842e46",
			"model": "monograph"
		}]
	],
	"pid": "uuid:5035a48a-5e2e-486c-8127-2fa650842e46",
	"model": "monograph"
        ....
}
```

Pro potřeby filtrování je rozšířen endpoint o možnost získání všech labels  které jsou s aktuálním uživatelem svázány. (Buď přes roli nebo přes IP adresu).  

Příklad: 

```json
{
	"lname": "not_logged",
	"firstname": "not_logged",
	"surname": "not_logged",
	"session": {},
	"roles": [{
		"name": "common_users",
		"id": 1
	}],
	"id": -1,
	"labels": ["covid"]
}
```  

## Přidělování DNNT značek 

Administrátorské procesy pro přidělování DNNT příznaků byly obohaceny o možnost přidělovat značky. 
Viz obrázky:

![Přiřazení dnnt příznaku](dnnt_images/dnnt-process.PNG)

Při vypnutém checkboxu se jedná o standardní přidělování případně odebírání příznaku dnnt (`dnnt:true`, `dnnt:false`) .  Pokud je možnost zapnutá, jedná se o přidělování  značky dokumentu. V případě, že dokument není dnnt, bude mu automaticky nastaven. 


## Procesy označování přes API z příkazové řádky

Přidání a odebrání značky "label-1" pro konkrétní pid:

```
curl -u user:pass -H "Content-Type: application/json" -d "{\"parameters\":[\"true\","label-1",\"uuid:530719f5-ee95-4449-8ce7-12b0f4cadb22\" ]}" -X POST http://localhost:8080/search/api/v4.6/processes?def=dnntlabel
```

```
curl -u user:pass -H "Content-Type: application/json" -d "{\"parameters\":[\"false\","label-1",\"uuid:530719f5-ee95-4449-8ce7-12b0f4cadb22\" ]}" -X POST http://localhost:8080/search/api/v4.6/processes?def=dnntlabel
```

Přidání a odebrání značky "label-1" pro csv soubor:

```
curl -u user:pass -H "Content-Type: application/json" -d "{\"parameters\":[\"true\","label-1",\"absolute_path_to_cvs_file\" ]}" -X POST http://localhost:8080/search/api/v4.6/processes?def=dnntcsvlabeledflag
```
```
curl -u user:pass -H "Content-Type: application/json" -d "{\"parameters\":[\"false\","label-1",\"absolute_path_to_cvs_file\" ]}" -X POST http://localhost:8080/search/api/v4.6/processes?def=dnntcsvlabeledflag
```

## Synchronizace s aplikací SDNNT 

Pro synchronizaci je v administračním rozhraní dostupný proces: 

![image](https://github.com/ceskaexpedice/kramerius/assets/675753/4a8fb677-ffac-4f37-8ade-115473fe5a45)

Před spuštěním je nutno mít nakonfigurované následující konfigurační parametry: 

```
sdnnt.check.local.api = https://kramerius.lib.cas.cz/search/api/v5.0   - odkaz na lokální instanci krameria
sdnnt.check.acronym=knav  - zkratka knihovny, koresponduje s registrem krameriu
```

Proces stáhne kompletní seznam, prochází napojenou instanci krameria a vytváří seznam změn. Ten je, po dokončení procesu, přítomen pod administrační volbou: 

![image](https://github.com/ceskaexpedice/kramerius/assets/675753/d4592056-f131-481e-adc6-fb2dd8ba2c71)

Po spuštění se vám zobrazí dialog, který obsahuje potřebné změny a ty je pak možno akceptovat:

![image](https://github.com/ceskaexpedice/kramerius/assets/675753/2d9a9d7f-0990-41b8-a73c-f39cb7585fc1)


## eduid.cz/Shibboleth

Pro poskytování děl v režimu DNNT je nezbytné nakonfigurovat instanci Krameria jako [Shibboleth service provider](https://www.eduid.cz/cs/tech/sp) a začlenit ji do federace. Po úspěšném zapojení bude Kramerius získávat následující atributy.
 
### Atributy z federace: 

1. [eduPersonUniqueId](https://www.eduid.cz/cs/tech/attributes/edupersonuniqueid) 
1. [eduPersonScopedAffiliation](https://www.eduid.cz/cs/tech/attributes/edupersonscopedaffiliation)
1. [eduPersonEntitlement](https://[www.eduid.cz/cs/tech/attributes/edupersonentitlement)

### Atributy z IP 

1. [Shib-Session-ID](https://shibboleth.atlassian.net/wiki/spaces/SP3/pages/2065335257/AttributeAccess) 
1. [Shib-Identity-Provider](https://shibboleth.atlassian.net/wiki/spaces/SP3/pages/2065335257/AttributeAccess)

Tyto atributy jsou předávány do instance Krameria ve formě HTTP hlaviček. Na straně Krameria jsou tyto atributy čteny a na základě pravidel definovaných v mapovacím souboru [shibrules.txt](https://github.com/ceskaexpedice/kramerius/wiki/K5_Shibboleth#mapuj%C3%ADc%C3%AD-soubor) jsou přicházejícím uživatelům přidělovány role. **Současně jsou atributy propisovány do logů pro Národní knihovnu pro každý přístup na chráněné dílo.**


Bližší popis nastavení naleznete [zde](https://github.com/ceskaexpedice/kramerius/wiki/K5_Shibboleth).
  

 










