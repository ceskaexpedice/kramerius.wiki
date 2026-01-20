# Kramerius – Dokumentace

Vítejte v dokumentaci systému **Kramerius** – modulární platformy pro správu a zpřístupnění digitálních knihovních sbírek.

Tato dokumentace popisuje **celý ekosystém Kramerius**: jeho základní principy, provoz, integrace i typické reálné scénáře nasazení v knihovnách.

---

## Začínáme (Getting Started)

Nevíte, kde začít?  
Zvolte si svou roli a projděte základní orientaci v systému:

👉 **[Getting Started](Getting_Started.md)**  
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

---

## Jak je dokumentace strukturována

Dokumentace je rozdělena do čtyř hlavních částí. Každá odpovídá na jiný typ otázek:

### 🧠 Core Concepts
Základní pojmy a principy systému.

Použijte, pokud chcete:
- pochopit, jak Kramerius funguje
- porozumět architektuře, bezpečnosti a procesům
- vytvořit si správný mentální model systému

👉 **[Core Concepts](Core_Concepts.md)**

---

### 🛠 Guides
Praktické návody „jak něco udělat“.

Použijte, pokud:
- instalujete nebo provozujete Kramerius
- pracujete s Admin klientem
- vyvíjíte nebo integrujete moduly

👉 **Guides** *(instalace, provoz, vývoj, bezpečnost)*

---

### 🔀 Scenarios
Ucelené průřezové návody pro reálné situace.

Použijte, pokud řešíte:
- zapojení knihovny do DNNT
- nasazení nové instance
- migraci dat
- kombinaci bezpečnosti, procesů a konfigurace

👉 **Scenarios** *(reálné situace napříč systémem)*

---

### 📚 Reference
Detailní technická dokumentace.

Použijte, pokud hledáte:
- REST API
- konfigurační parametry
- formáty dat
- bezpečnostní detaily

👉 **Reference**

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
