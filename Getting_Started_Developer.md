# Getting Started – Vývojář / Integrátor

Tato stránka slouží jako **vstupní rozcestník pro vývojáře a integrátory**, kteří pracují s platformou Kramerius z pohledu **integrace, rozšiřování a vývoje vlastních řešení**.

Nejde o detailní technický manuál, ale o **orientační přehled**:
- s jakými částmi systému vývojář pracuje
- jaká rozhraní Kramerius poskytuje
- kde v dokumentaci pokračovat dál

---

## Pro koho je tato stránka

Určeno pro **vývojáře a integrátory**, kteří:
- integrují Kramerius s externími systémy
- využívají nebo rozšiřují REST API
- vyvíjejí vlastní moduly, nástroje nebo procesy
- automatizují práci nad obsahem

Pokud řešíte instalaci, provoz nebo konfiguraci infrastruktury, pokračujte na  
**Getting Started – Administrátor**.

---

## Role vývojáře v Kramerius

Vývojář v Krameriovi typicky řeší:

- práci s **REST API** Krameria
- integraci s externími systémy a službami
- vývoj doplňkových modulů a nástrojů
- napojení na **procesní framework**
- testování a ladění integračních scénářů

> Tato stránka slouží jako rozcestník a checklist, nikoli jako krokový návod.

---

## S jakými částmi systému vývojář pracuje

Z pohledu vývojáře se Kramerius skládá z následujících částí:

### Kramerius Core (REST API)
Hlavní integrační rozhraní systému:
- práce s digitálními objekty a metadaty
- správa procesů
- vyhledávání a přístup k obsahu

➡️ Viz **Reference – REST API**.

---

### UI klienti
- čtenářské UI
- Admin Client

Vývojář:
- typicky UI nerozvíjí přímo
- ale musí rozumět jeho chování a vazbě na API

---

### Repository (Akubra / Fedora)
- fyzické uložení digitálních objektů
- struktura a vztahy mezi objekty

Vývojář s repozitářem obvykle pracuje **nepřímo prostřednictvím API**, ale měl by znát základní principy.

➡️ Viz **Core Concepts – Repository**.

---

### Solr
- indexace a vyhledávání obsahu
- práce s dotazy, filtry a výsledky

➡️ Viz **Core Concepts – Search** a **Reference – Solr**.

---

### Procesní framework
- spouštění a řízení procesů
- automatizace a dávkové operace
- možnost vývoje vlastních procesů

➡️ Viz **Guides – Procesy** a **Reference – Process Framework**.

---

### Bezpečnost a autentizace
- práce s autentizací (tokeny, role)
- respektování autorizačního modelu systému
- zabezpečení API volání

➡️ Viz **Core Concepts – Security Model**.

---

## Jak pokračovat dál

Pro detailní informace pokračujte do těchto částí dokumentace:

- **Guides – Vývojář / Integrátor**  
  Praktické scénáře integrace a vývoje

- **Reference – REST API**  
  Kompletní popis endpointů a datových struktur

- **Core Concepts**  
  Základní pojmy a architektura platformy

- **Reference – Process Framework**  
  Technický popis procesů a jejich běhu

---

## Co tato stránka nepokrývá

Tato stránka:
- neřeší instalaci ani provoz systému
- nepopisuje interní implementaci jádra
- nenahrazuje referenční dokumentaci API

Slouží jako **vstupní bod do dokumentace pro roli vývojáře / integrátora**.
