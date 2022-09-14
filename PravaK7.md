#Přístupová práva
[[_TOC_]]

# Úvod

Systém práv pro systém vychází ze [[systému práv v K5|PravaK5]]. Na straně K7 došlo k úpravám:

 - byla vytvořena role kramerius_admin která nahrazuje dřívější roli k4_admins (k4_admins zůstává pouze z důvodu zpětné kompatibility, v pozdějších verzích bude jádrem aktivně mazána)
 - došlo ke zrušení nepoužívaných akcí a přejmenování stávajících, případně byly některé akce sloučeny do jedné 


# Akce

Reprezentované akce v K7:  

- *a_read/Číst* - Akce čti definuje operaci číst data (obrázky). _Pokud má uživatel práva tuto akci provádět, objeví se mu  velký náhled, vygeneruje PDF nebo zobrazí deepZoom prohlížečka._
- *a_pdf_read/Pdf a tisk* - Definuje použití endpointu pro generování pdf dokumentů případně tisku
- *a_delete/Mazání* - Smazání objektu, resp. spuštění procesu mazání nad objektem. 
- *a_process_read/Ćtení procesů* - Možnost si číst procesy (v admin rozhraní zobrazit tabulku spuštěných procesů) 
- *a_process_edit/Správa procesů* - Možnost číst a spravovat procesy (v admin rozhraní zobrazit tabulku spuštěných procesů s 
možností spravovat proces = zastavit proces, smazat proces, vstoupit do detailu a prohlížet logy). Pokud má uživatel nadefinovanou tuto akci, nemusí mít již definovanou akci _a_process_read_
- *a_owner_process_edit/Správa vlastních procesů*  - Možnost číst a spravovat _svoje_ procesy, tedy procesy spuštěné konkrétním uživatelem.  
- *a_index/Indexace*  - Možnost spustit indexaci na konkrétním objektu.
- *a_rebuild_processing_index/Rebuild procssing indexu*  - Možnost spuštění procesu pro rebuild processing indexu. 
- *a_import/Import* - Možnost spuštění importního procesu. Pokrývá operace import FOXML a NDK-METS balíčku.    
- *a_set_accessibility/Přístupnost* - Možnost spuštění procesu nastavení nastavení přístupnosti objetů, 
pokrývá operace nastavení příznaku i nastavování a rušení licencí 
- *a_set_accessibility/Přístupnost* - Možnost spustit nastavení přístupnosti případně licence 
- *a_export_cdk/Export do ČDK* - Přístup pro ČDK
- *a_statistics/Statistiky* - Možnost číst statistky
- *a_statistics_edit/Editace statistik* - Možnost mazání statistik
- *a_export_replications/Export replikace* - Umožnění replikace titulu 
- *a_import_replications/Import replikace* - Umožnění spuštění procesu replikace
- *a_rights_edit/Editace práv* - Umožnění editace práv
- *a_criteria_read/Kritéria* - Umožnění čtení kritérií.
- *a_collections_read/Čtení sbírek* - Umožní číst/zobrazit seznam sbírek
- *a_collections_edit/Editace sbírek* - Umožní upravovat sbírky případně vybranou sbírku 
- *a_able_tobe_part_of_collections* - Právo umožní uživatelům přidávat vybrané díla do sbírek. 
V případě, že je právo nastaveno na úrovni repositáře, pak má uživatel právo přidávat všechny objekty. 
- *a_generate_nkplogs/Generování NKP logů* - Akce pro spuštění generování NKP logů 
- *a_roles_edit/Editace rolí* - Akce přidávání/mazaní/editace rolí 
- *a_roles_read/Čtení rolí* - Akce čtení rolí
- *a_admin_read/Admin čtení* - Přístup do administračního rozhraní

# Dědičnost objektů

Práva jsou postavena na dědičnosti práv napříč strukturou (od kořene stromu směrem dolů), tedy pokud je něco nadefinovýno 
Jednotlivé objekty jsou spolu spojeny vazbami a vytváří strom. Systém práv respektuje dědičnost mezi objekty a právo, které je definované na vyšší úrovni, je platné i pro úrovně nižší. Interpretace jde vždy odspodu (od listů) až po vrchní objekt REPOSITORY. 

Příklad hierarchie: 

![Hierarchie](rights/fedora-obj-tree.png)
  

Tedy pro příklad, pokud má systém zkoumat zda má uživatel právo na čtení dat pro určitou stránku periodika, nejdřív zkoumá zda není právo nadefinováno přímo na stránce, pokud není (nebo je ale nemohlo rozhodnout), pak se přejde o úroveň výš a to opakuje dokud systém nerozhodne nebo neskončí na nejvyšším objektu.

# Sbírky

Od verze 5.3.5 je podporováno přidávání práv na úrovni virtuálních sbírek. V případě, že titul patří do virtuální sbírky (případně do více sbírek) je jeho strom obohacen o  patřičnou virtuální sbírku (či sbírky). Strom pak může vypdat následovně.
 

![Sbírky](rights/collections-path.png)

Popis administrace virtuálních sbírek [zde](https://github.com/ceskaexpedice/kramerius/wiki/PravaGUI#administrace-pr%C3%A1v-pro-virtu%C3%A1ln%C3%AD-sb%C3%ADrky)

# Dodatečná podmínka a parametry podmínky

Dodatečná podmínka umožňuje rozhodovat na základě dalších dodatečných kritérií, které jsou známy 
až  při běhu programu (IP adresa, metadata objektu atd..).  Podmínka 
může být definována třídou nebo skriptem. Výsledek vyhodnocení podmínky může mít tři stavy *ANO*, *NE* a *NEVÍM*, kde 
třetí stav nevím se aplikuje v případě, že dodatečná podmínka není schopna rozhodnout a ponechává 
rozhodnutí na "vyšší instanci".   

Parametry podmínky jsou další potřebné informace pro vyhodnocení pomdmínky. Parametry jsou uživatelsky 
definované.

## Modelový příklad

![Příklad](rights/prava-scenardefault.png)


Obrázek je pořízen z administrátorského rozhraní krameria. Jsou na něm vidět nadefinovaná práva 
pro objekt REPOSITORY a akci ČÍST - read. 

* První definice říká, že uživatelé role k4_admins mohou číst data z aplikace bez jakýchkoliv dalších podmínek. 
* Druhá definice zaručuje právo čtení pro uživatele přicházející z adres 194.XXX.XXX.XXX nebo 84.XXX.XXX.XXX. Jedná se o tzv. benevolentní filtr. Ten nerozhoduje záporně pouze rohodne stavem NEVIM, čímž předá řízení dalšímu pravidlu v pořadí.
* Poslední pravidlo rozhoduje na základě metadat. Pokud má dotazovaný objekt v metadatech řečeno, že je veřejný, povolí jeho zobrazení.  V opačném případě zobrazení dokumentu zakáže.
 

## Krameriem definované dodatečné podmínky

- *Příznak kramerius:policy* - Podmínka rozhodne stavy ANO nebo NE. Zkoumá metadata dotazovaného objektu a rozhoduje se podle příznaku kramerius:policy. Pokud obsahuje literal policy:private, pak se jedná o neveřejný dokument, v opačném případě o veřejný.
- *IP Filter benevolentní* - Benevolentní filter rozhodne stavy ANO nebo NEVIM. Zkoumá IP adresy návštěvníků. Jako parametry očekává regulární výrazy oddělěné středníkem. Pokud některá z IP adres vyhovuje některému z patternů zapsaném v parametrech práva,  vrací stav ANO, v opačném případě vrací stav NEVIM. 
- *IP Filter skriktní*  - Podmínka má stejnou logiku jako ta předchozí  s tím, že rozhodováné stavy ANO nebo NE. Buď povolí přístup nebo zakáže.
- *Domain Filter benevolentní* - Filtr rozhodne stavy ANO nebo NEVIM. Pracuje podobně jako IP filter benevolentní s tím, že místo IP adres operuje s doménou získanou z DNS.
- *Domain Filter skriktní*  - Domain varianta sktritního filtru. 
- *Pohyblivá zeď* - Podmínka rozhodne stavy ANO nebo NE. Zkoumá metadata dotazovaného objektu a nadřazených objektů. Jako parametr podmínka očekává počet let, po kterých musí být objekt chráněný. Z metadat vyčte rok vydání a porovná ho s vypočítaným datem (nyní - počet let z paremetru podmínky). **Pozn.: Jedná se o dynamické pravidlo které se vyhodnocuje v rámci běhového prostředí. Neaplikuje se při vyhledávání a pokud uživatel chce toto pravidlo použít pro zobrazení veřejně dostupných dokumentů doporučujeme následující postup. [[Veřejně přístupné dokumenty|verejne_dokumenty]]** 
- *Model's filter benevolentní* - Rozhoduje stavem ANO a NEVIM. Pokud je v parametrech kritéria uveden model objektu na který se uživatel dotazuje, či model některého z nadřazených objektů, rozhodne stavem ANO. V opačném případě rozhodne staven NEVIM.
- *Model's filter, negace - benevolentní* - Negace předchozího filtru. Rozhoduje stavem ANO a NEVIM. Pokud je v parametrech kritéria uveden model objektu na který se uživatel dotazuje, či model některého z nadřazených objektů, rozhodne stavem NEVIM. V opačném případě rozhodne stavem ANO.

- *Filtr obálek a obsahů - benevolentní* - Zkoumá BIBLIO_MODS dotazované stránky a zjišťuje, zda stránka není typu: "FrontCover", "TableOfContents", "FrontJacket", "TitlePage", "jacket". Rozhoduje stavem ANO a NEVIM. Pokud je stránka požadovaného typu, rozhoduje stavem ANO v opačném případě rozhoduje stavem NEVIM. 

- *DNNT Flag* - Příznak DNNT. Slouží pro zapezpečení titulu, který má být zpřístupněn v režimu DNNT. Pravidlo mělo by být kombinováno s konkrétní rolí.
- *DNNT Flag combined with IP Filter* - Příznak DNNT s IP filtrem. 
- *PDF DNNT Flag for securing pdf resource* - Příznak umožňuje zakázat tisk a generování PDF pro díla, která byla poskytnuta v DNNT. 

- *DNNT Label* - Kontroluje label. Zúžení pravidla dnnt. Uživatel musí mít právo na konkretní label. 
- *DNNT Label combined with IP filter* - Kontroluje label a IP adresu.  Uživatel musí mít právo na konkretní label a zároveň musí přicházet z konkrétní ip adresy
 
- *PDF DNNT Labels for securing pdf resource* - Příznak umožňuje zakázat tisk a generování PDF pro díla, která byla poskytnuta pod určitým labelem.  
 


# Interpretace definovaných pravidel

Před rozhodováním, které pravidlo se uplatní, dochází nejdřív k jejich seřazení.  Poté se seřazená množina prochází a interpretuje. 

Pořadí vykonávání si může administrátor zkontrolovat v dialogu práv. Zde platí, čím výš je pravidlo tím dřív se aplikuje.


# Řazení pravidel

Řazení pravidel se řídí dle následujících principů: 

- Dle priority
- Dle síly kritéria
- Dle dědičnosti
- Dle času přidání


První se seřadí práva bez jakýchkoliv podmínek. Ta by se měla přidělovat konkrétním rolím a měla by znamenat, že daná role má právo na objekt bez jakýchkoliv výhrad. 

Dále se řadí dle priority pokud je větší nebo rovna 1. Platí, že čím vyšší, tím víc prioritizované pravidlo. Pravidlo s prioriotou nula by mělo odpovídat pravidlu s nezadanou prioritou. Pokud budou mít dvě pravidla stejnou prioritu pak platí, ze výš je to dříve zadavané (řazení dle času přidání).


Následuje rozdělění dle úrovně kritéria. Kriteria jsou formálně rozdelena na úrovně MAX, NORMAL a MIN. Nejdříve se řadí kriteria v "přihrádce" MAX, poté NORMAL a nakonec MIN. V každé "příhrádce" se respektuje řazení dle dědičnosti (tzn. Pravidla blíž listu stromu má výšší váhu, směrem ke kořenu se pak váha snižuje)  a pokud jsou pravidla na stejné hierarchické úrovni, pak dle času přidání. 

### Poznámka
V K4 jsou v úrovni MAX definovány pouze filtry (IP i Domain), ostatní kritéria mají úroveň NORMAL. Tímto jsou reflektovány případy, kdy na nejvyšší úrovni repositáře (REPOSITORY) jsou definovaná adresy pro přístup (IP filtry) a na různých, nižších úrovních pak ostatní dodatečné podmínky (MovingWall, Příznak, atd..). IP filtry se budou zpracovávat dřív, než ostatní dodatečné podmínky i když jsou (ty dodatečné podmínky) definované na nižší konkrétnější úrovni.


# Řazení pravidel podmínek pro DNNT 

Práva, která obsahují podmínku DNNT mají svoji vlastní prioritu a řadí se mimo výše zmíněná pravidla. Řazení je následující: 
 - Dodatečná podmínka DNNT Flag a DNNT Flag combined with IP Filter je zařazena vždy na posledním místě
 - Dodatečná PDFDNNTFlag je zařazena vždy na prvním místě

  
# Příklady nastavení krameria
V další části uvedu pár příkladů nastavení krameria. 

  
### Pohyblivá zeď
Rohoduje na základě data vydaní a počtu let, po které má být dílo chráněno.  Datum vydání je přístupné v metadatech objektu (konkrétně BIBLIO_MODS), počet let je parametrem dodatečné podmínky.  Zde je zobrazaná tabulka práv pro periodikum Dějiny a současnost.  

![Moving wall](rights/prava-scenarmw.png)

Z obrázku je patrno, že je podmínka pohyblivé zdi nastavena na dvou úrovních. Na celém repositáři, kde je nastaven počet let  70 a na samotném titulu,  kde je pak podmínka předefinována na hodnotu 110.
 

#### Poznámky k implementaci
Pravidlo zkoumá stream BIBLIO_MODS hledá datum v následujícíh elementech:

- Element *originInfo* 
```
<mods:originInfo>
   ...
   ...
   <mods:dateIssued>1862</mods:dateIssued>
</mods:originInfo>
```
- Element *originInfo* s atributem *publisher*  
```
<mods:originInfo transliteration="publisher">
   ...
   ...
   <mods:dateIssued>1862</mods:dateIssued>
</mods:originInfo>
```
- Element *part*   
```
<mods:part>
   ...
   ...
   <mods:date>1941</mods:date>
</mods:part>
```

Očekávaný formát datumu může dle specifikace (http://www.ndk.cz/standardy-digitalizace) být:
```
 RRRR                  specifikuje konkretní rok
 RRRR - RRRR           specifikuje rozsah let
 MM. RRRR              specifikuje konkretní měsíc 
 MM.-MM. RRRR          specifikuje rozsah měsíců
 DD. MM. RRRR          specifikuje konkretní den, měsíc a rok
 DD. - DD. MM. RRRR    specifikuje rozsah dní 
```


Pokud datum vydání není v metadatech uvedeno, rozhodne stavem NOT_APPLICABLE


### Předplatitelé
Podmínku předplatitelů určitého ročníku periodika lze vyjádřit jako vazbu speciálně definované skupiny uživatelů (PREDPLATITELE_1996) a 
ročníku, kterého se toto právo dotýká. Zde není potřeba žádné dodatečné podmínky. 

![Předplatitelé](rights/prava-scenarpredplatitele.png)
  
### Exkluzivní přistup dle IP address (administrátorské akce)
Poslední příklad ukazuje způsob jak omezit přístup (např. k administátorským akcím) tím, že je umožníme spouštět jenom 
ze nám známého rozsahu adres. 

![IP adresy](rights/prava-scenarexcluisveips.png)

[[Díla nedostupná na trhu|DNNT]]

[[Popis uživatelského rozhraní|PravaGUI]]

  