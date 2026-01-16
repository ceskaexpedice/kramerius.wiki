# Getting Started – Vývojář / Integrátor

Tato stránka slouží jako **úvodní rozcestník pro vývojáře a integrátory**, kteří pracují s platformou Kramerius z hlediska rozšiřování, integrace a vývoje vlastních řešení.

Nejde o detailní technický manuál, ale o **orientační přehled** toho:
- s jakými částmi systému vývojář pracuje
- jaké rozhraní Kramerius poskytuje
- kam pokračovat pro detailní informace

---

## Pro koho je tato stránka

Určeno pro **vývojáře a integrátory**, kteří:
- integrují Kramerius s dalšími systémy
- využívají nebo rozšiřují REST API
- vyvíjejí vlastní moduly nebo nástroje
- automatizují práci pomocí procesů

Pokud řešíte instalaci, provoz nebo konfiguraci infrastruktury, použijte **Getting Started – Administrátor**.

---

## Role vývojáře v Kramerius

Vývojář v Krameriovi typicky řeší:

- využití a rozšíření **REST API**
- integraci s externími systémy
- vývoj doplňkových modulů a nástrojů
- napojení na **procesní framework**
- testování a ladění integračních scénářů

> Tato stránka slouží jako checklist, nikoli jako krokový návod.

---

## S jakými částmi systému vývojář pracuje

Z pohledu vývojáře se Kramerius skládá z následujících částí:

### Kramerius Core (REST API)
- hlavní integrační rozhraní systému
- práce s digitálními objekty, metadaty a procesy

➡️ Viz **Reference – REST API**.

---

### UI klienti
- čtenářský UI a Admin Client
- možnost napojení nebo rozšíření chování na straně klienta

---

### Repository (Akubra / Fedora)
- ukládání digitálních objektů
- struktura a vztahy mezi objekty

Vývojář obvykle pracuje nepřímo prostřednictvím API.

---

### Solr
- indexace a vyhledávání
- práce s vyhledávacími dotazy a výsledky

---

### Procesní framework
- spouštění a řízení procesů
- automatizace a dávkové operace
- možnost vývoje vlastních procesů

---

### Bezpečnost a autentizace
- práce s autentizací (tokeny, role)
- respektování autorizačního modelu systému

---

## Bezpečnost

Vývojář by měl rozumět:
- principům bezpečnostního modelu
- vazbě mezi uživatelem, rolí a oprávněními
- způsobu, jakým jsou zabezpečena API

Doporučené čtení:
- [Security Model](Core_Concepts_Security.md) – základní principy

> Detailní popis tokenů, claimů a endpointů patří do **Reference → Security**.

---

## Jak pokračovat dál

Pro detailní informace pokračujte do následujících částí:

- [Reference – REST API](Reference_API.md) – kompletní popis rozhraní
- [Guides – Vývoj](Guides_Developer.md) – praktické scénáře a příklady
- [Core Concepts](Core_Concepts.md) – základní pojmy a architektura
- Dokumentace **Process Frameworku** – vývoj a běh procesů

---

## Co tato stránka nepokrývá

Tato stránka:
- neřeší instalaci ani provoz systému
- nepopisuje detailně interní implementaci jádra
- nenahrazuje referenční dokumentaci API

Slouží jako **vstupní bod do dokumentace pro roli vývojáře / integrátora**.
