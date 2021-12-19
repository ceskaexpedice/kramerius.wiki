### Projekt rozvoje K7

Text popisuje požadované rozšíření funkcionality systému Kramerius verze 7 o rozšířenou podporu dokumentů ve formátu pdf a epub.

* Indexuje se plný text dokumentu.
* Pokud PDF nebo EPUB obsahuje ToC, Seznam kapitol apod. budou tyto informace indexovány do SOLR s vyšší váhou.
* Implementovány jsou nové čtečky PDF a ePUB
* Základní ovládací prvky jsou součástí standardního “panelu” pro ovládání všech typů dokumentů. (podobně jako u přehrávačky apod.)

Systém pracuje s dalšími funkcemi Krameria a Správy uživatelů jako je označování Oblíbených a Poznámky.

Další společné funkce 
* Citace a tvorba permanentního linku
* Stažení dokumentu nebo jeho části
* Tisk dokumentu nebo jeho části dle licence
* Zvýraznění části textu
* Zoomování a přecházení mezi stranami

Základní operace jsou součástí Krameria, pro pokročilé bude možnost stažení a otevření v pokročilejším externím nástroji - asociované aplikaci, u které mohou být dostupné další funkce. (vázáno na oprávnění) 

Specifické funkce čtečky PDF
* Zobrazování stran, částí, kapitol  (podobně jako to je u digitalizovaných dokumentů)

Specifické požadavky na čtečku EPUB
* Pro ePub (volitelně) reflow dokumentu podle šířky okna.

Formáty zahrnují
* EPUB 2
* EPUB 3 (pokud neobsahuje JavaScript, multimediální soubory nebo jiný rizikový obsah)
* PDF/A-1
* PDF/A-2


Zobrazení dokumentu pro právě jednoho uživatele
Funkce určená pro zobrazení dokumentu pro právě jednoho uživatele na místě samém i v rámci vzdáleného přístupu. 
Systém musí řešit zpřístupnění dokumentu, jeho uvolnění s nastaveným timeout.
Rezervace dokumentu a notifikace uživatele mailem.

U dokumentu v klientovi je zobrazen stav dostupnosti.
V případě prohlíženého nebo rezervovaného dokumentu systém zobrazuje hlášku o využívání jiným uživatelem.
Je řešeno jedno zobrazení jednoho exempláře v rámci jedné implementace digitální knihovny Kramerius (jádro).
