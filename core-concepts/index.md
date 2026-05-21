# Core Concepts

Tato sekce vysvětluje **základní pojmy a principy** platformy Kramerius.  
Core Concepts jsou stavebním kamenem pro Guides, Reference a Scenarios.

---

## Co je Kramerius

Kramerius je modulární systém pro digitální knihovny:

- správa a zpřístupnění digitálních dokumentů
- dlouhodobé ukládání objektů v **Akubra/Fedora repository**
- indexace a vyhledávání dokumentů přes **Solr**
- plánování a spouštění procesů přes **Procesní framework**
- řízení přístupu a bezpečnosti uživatelů

---

## Architektura

Kramerius je dodáván jako **WAR soubor**, který běží v aplikačním serveru **Tomcat**. Aplikace využívá několik externích a interních modulů pro správu dat, vyhledávání, autentizaci a orchestrace procesů.

```mermaid
flowchart TB
  subgraph Tomcat
    KrameriusWAR["Kramerius WAR (Tomcat)"]
  end

  KrameriusWAR -->|využívá| PostgreSQL["PostgreSQL\n(metadata + access rights)"]
  KrameriusWAR -->|vyhledávání| Solr["Solr (search, processing, logs)"]
  KrameriusWAR -->|spouští procesy| ProcFramework["Procesní framework"]
  ProcFramework -->|používá| Akubra["Akubra Storage\n(object & datastream)"]
  KrameriusWAR -->|používá| Akubra
  Akubra -->|využívá| Hazelcast["Hazelcast Server\n(distributed locking)"]
  KrameriusWAR --> IIIF["IIIF Image Server"]
  KrameriusWAR --> Keycloak["Keycloak\n(authentication)"]
```

---

## Klíčové role

Platforma rozlišuje role podle typu práce:

- **Kurátor / Knihovník** – správa obsahu, sbírek a metadat
- **Administrátor** – instalace, konfigurace, provoz, bezpečnost a monitoring
- **Vývojář / Integrátor** – napojení na API, vývoj modulů, integrace systémů

> Každá role má svou sekci **Getting Started**, odkud vede do vhodných Guides a Reference.

---

## Procesy v Krameriovi

Procesy slouží pro dávkové úlohy a automatizaci:

- Spouštění procesů probíhá **z Admin UI → sekce Procesy**
- Ve skutečnosti Admin UI **volá REST API Manageru procesního frameworku**
- Manager pak procesy plánuje, spouští a monitoruje
- Procesy zahrnují například:
    - import nových dokumentů
    - hromadné úpravy obsahu
    - dlouhotrvající dávkové operace

➡️ Detailní popis procesů najdete v dokumentaci **Process Framework**.

---

## Security v Krameriovi

Bezpečnost je klíčový prvek systému:

- **Role-based access control (RBAC)** – oprávnění se váží k rolím uživatelů
- **Uživatelé a skupiny** – správa v centrálním IdP (např. Keycloak)
- **Autentizace** – tokeny a přihlášení přes IdP
- **Autorizace** – řízení přístupu k obsahu a funkcím podle rolí
- **Kurátor** – spravuje přístup k digitálním sbírkám a metadatům
- **Administrátor** – nastavuje bezpečnostní politiku a propojení s IdP
- **Vývojář** – respektuje autorizaci při volání API a integracích

➡️ Detailní principy viz [Security Model](../reference/security/Security.md)

---

## Další klíčové pojmy

- **Repository** – úložiště digitálních objektů (Akubra/Fedora)
- **UI klienti** – Admin Client, Čtenářský klient
- **Plugins / Moduly** – rozšiřitelné funkce Krameria
- **Profiles** – konfigurace spouštěných procesů

---

## Jak používat Core Concepts

- Slouží jako **výchozí bod pro nové uživatele**
- Guides a Scenarios často odkazují na pojmy z Core Concepts
- Reference poskytuje přesné detaily, které jsou zde jen konceptuálně zmíněny
