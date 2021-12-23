Rozšíření systému Kramerius verze 7 o rozšířenou podporu dokumentů ve formátu pdf a epub.
V rámci klienta jsou použity nové prohlížečky.

Indexuje se plný text dokumentu. Pokud PDF nebo EPUB obsahuje ToC, Seznam kapitol apod. budou tyto informace indexovány do SOLR s vyšší váhou.

Společné chování pro dokumenty PDF a ePUB
Základní ovládací prvky pdf souboru by se měly dostat na standardní “panel” pro ovládání všech typů dokumentů. (podobně jako u přehrávačky apod.)
Systém bude pracovat s dalšími funkcemi Krameria a Správy uživatelů jako je označování Oblíbených a Poznámky.

### Společné funkce v rámci klienta 
* Citace a tvorba permanentního linku
* Stažení dokumentu nebo jeho části  dle licence (pro E-PV defaultně nedostupné)
* Tisk dokumentu nebo jeho části dle licence (pro E-PV defaultně nedostupné)
* Zvýraznění části textu
* Zoomování a přecházení mezi stranami

Základní operace jsou součástí Krameria, pro pokročilé funkce je určena možnost stažení a otevření souboru v externím nástroji - (vázáno na oprávnění a licenci dokumentu) 
### Specifické funkce pro čtečku PDF
Zobrazování stran, částí, kapitol  (podobně jako to je u digitalizovaných dokumentů).
### Specifické funkce pro čtečku EPUB
Pro ePub umožňuje čtečka  reflow dokumentu podle šířky okna.

Podporované formáty 
EPUB 2, EPUB 3 (pokud neobsahuje JavaScript, multimediální soubory nebo jiný rizikový obsah), PDF/A-1, PDF/A-2
 
Akceptované formáty
EPUB 3 (pokud obsahuje JavaScript, multimediální soubory nebo jiný rizikový obsah), obecný PDF


### Specifické funkce pro elektronický povinný výtisk
Zobrazení dokumentu pro právě jednoho uživatele
Funkce je určena pro zobrazení dokumentu pro právě jednoho uživatele na místě samém, s vyloučením zobrazení v rámci vzdáleného přístupu. 
Systém řeší zpřístupnění dokumentu a uvolnění s nastaveným timeout. Probíhá kontrola aktivity čtenáře, aby nedošlo k automatickému uvolnění v průběhu používání. 
Rezervace dokumentu a notifikace uživatele mailem.
Zpřístupnění vyžaduje přihlášeného uživatele.

U dokumentu je v klientovi zobrazen stav dostupnosti. V případě prohlíženého nebo rezervovaného dokumentu systém zobrazí hlášku o využívání jiným uživatelem.

Funkce řeší v první etapě jedno zobrazení jednoho exempláře v rámci jedné implementace digitální knihovny Kramerius (jádro).

