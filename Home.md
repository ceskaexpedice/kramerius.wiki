# Kramerius – Dokumentace

Vítejte v dokumentaci systému **Kramerius** – modulární platformy pro správu a zpřístupnění digitálních knihovních sbírek.

Tato dokumentace popisuje **celý ekosystém Kramerius**: jeho základní principy, provoz, integrace i typické reálné scénáře nasazení v knihovnách.

---

## Začínáme (Getting Started)

Nevíte, kde začít?  
Zvolte si svou roli a projděte základní orientaci v systému:

👉 **[Getting Started](getting-started/index)**  
*(Kurátor / Administrátor / Vývojář)*

Getting Started vám pomůže:
- pochopit, jakou část dokumentace potřebujete
- vybrat správnou cestu podle vaší role
- neztratit se v technických detailech

---

## Co je Kramerius

Kramerius je systém pro:
- správu digitálních dokumentů a metadat
- dlouhodobé ukládání digitálních objektů (Akubra / Fedora)
- indexaci a vyhledávání (Solr)
- řízení importních a hromadných procesů
- správu přístupových práv a bezpečnosti

Jádro systému běží jako **Java aplikace v Tomcatu** a poskytuje **REST API**.  
Nad jádrem existují samostatné klientské aplikace (Čtenářský a Admin klient) a navazující moduly.

Kramerius 7 je aktuální verzí publikačního systému pro digitální knihovny Kramerius.
Kramerius je open source sw řešení pro zpřístupnění digitálních dokumentů. Primárně je určen pro digitalizované knihovní sbírky, monografie a periodika. Využit může být ke zpřístupnění dalších typů dokumentů např. map, hudebnin a starých tisků, kronik, případně částí dokumentů jako jsou články a kapitoly. Systém je vhodný také pro digital born dokumenty, tedy dokumenty, které vznikly v elektronické podobě. Kramerius je průběžně upravován tak, aby struktura metadat odpovídala standardům vyhlašovaným Národní knihovnou České republiky. Systém poskytuje rozhraní pro přístup koncových uživatelů, zajišťující vyhledávání v metadatech a v plných textech, generování vícestránkových PDF dokumentů z vybraných stran, vytváření virtuálních sbírek a další operace nad uloženou sbírkou digitálních dokumentů.
Verze 7 využívá plně úložiště Akubra a nového schéma indexu vyhledávacího systému SOLR. Klientské prostředí zahrnuje uživatelského klienta a administrátorského určeného na správu systému. Nově vyvinutá funkcionalita : administrace, virtuální sbírky, podpora PDF/ePUB, licencování a další. Pro migrace z předchozí verze jsou připraveny pomocné utility.
Po úvodním testování na datech Moravské zemské knihovny byla verze Kramerius 7 uvolněna veřejně k produkčnímu nasazení.
Vytvoření software Kramerius 7 bylo podpořeno z programu MK ČR NAKI II při realizaci projektu „RightLib - elektronické zpřístupnění chráněných publikací“ (DG18P02OVV002)

---

## Jak je dokumentace strukturována

Dokumentace je rozdělena do čtyř hlavních částí. Každá odpovídá na jiný typ otázek:

### 🧠 Core Concepts
Základní pojmy a principy systému.

Použijte, pokud chcete:
- pochopit, jak Kramerius funguje
- porozumět architektuře, bezpečnosti a procesům
- vytvořit si správný mentální model systému

👉 **[Core Concepts](core-concepts/index.md)**

---

### 🛠 Deployment
Praktické návody „jak nasadit“.

👉 **[Deployment](reference/deployment/index)**

### 🛠 Guides
Praktické návody „jak něco udělat“.

Použijte, pokud:
- instalujete nebo provozujete Kramerius
- pracujete s Admin klientem
- vyvíjíte nebo integrujete moduly

👉 **[Guides](guides/index.md)**

---

### 🔀 Scenarios
Ucelené průřezové návody pro reálné situace.

Použijte, pokud řešíte:
- zapojení knihovny do DNNT
- nasazení nové instance
- migraci dat
- kombinaci bezpečnosti, procesů a konfigurace

👉 **[Scenarios](scenarios/index.md)**

---

### 📚 Reference
Detailní technická dokumentace.

Použijte, pokud hledáte:
- REST API
- konfigurační parametry
- formáty dat
- bezpečnostní detaily

👉 **[Reference](reference/index.md)**

---

## Jak dokumentaci používat

- **Noví uživatelé** → Getting Started
- **Porozumění systému** → Core Concepts
- **Konkrétní úkol** → Guides
- **Reálný problém** → Scenarios
- **Technické detaily** → Reference

---

## Přispívání a vývoj dokumentace

Dokumentace se vyvíjí spolu se systémem Kramerius.  
Jednotlivé části se mohou zpřesňovat, ale základní struktura zůstává stabilní.
