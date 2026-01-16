# Kramerius – Dokumentace

Vítejte v dokumentaci systému **Kramerius** – otevřené platformy pro správu a zpřístupnění digitálních knihovních sbírek.

Tato dokumentace je určena pro různé role: knihovníky, systémové administrátory i vývojáře.  
Je strukturována tak, aby bylo možné **rychle se zorientovat** a následně jít do hloubky podle potřeby.

---

## Začínáme (Getting Started)

Nevíte, kde začít?  
Zvolte si svou roli a pokračujte přes příslušný rozcestník:

👉 **[Getting Started](Getting_Started.md)** – výběr role (Kurátor / Administrátor / Vývojář)

---

## Co je Kramerius

Kramerius je modulární systém pro:
- správu digitálních dokumentů a metadat
- dlouhodobé ukládání digitálních objektů
- indexaci a vyhledávání
- řízení importních a hromadných procesů
- řízení přístupových práv a bezpečnosti

Systém je navržen tak, aby byl:
- rozšiřitelný pomocí pluginů a procesů
- integrovatelný přes REST API
- provozovatelný v různých prostředích (Docker, Kubernetes, on-premise)

---

## Základní přehled

Pokud chcete nejprve pochopit systém jako celek, doporučujeme:

- **[Architecture](Architecture.md)** – komponenty systému a jejich vztahy
- **[Core Concepts](Core_Concepts.md)** – klíčové pojmy (repository, procesy, pluginy, profily)
- **[Security Model](Core_Concepts_Security.md)** – role, oprávnění a principy zabezpečení

---

## Návody a reference

Dokumentace je rozdělena do dvou hlavních typů obsahu:

### Guides
Praktické návody a scénáře:
- instalace a deployment
- práce s Admin klientem
- provozní a bezpečnostní postupy
- vývoj a integrace

👉 viz sekce **Guides**

### Reference
Detailní technická dokumentace:
- REST API
- konfigurační parametry
- bezpečnostní detaily
- formáty a struktury dat

👉 viz sekce **Reference**

---

## Jak dokumentaci používat

- **Začátečníci**: začněte přes *Getting Started*
- **Provoz a architektura**: pokračujte přes *Architecture* a *Core Concepts*
- **Konkrétní úkol**: jděte rovnou do *Guides*
- **Integrace a detaily**: použijte *Reference*

---

## Přispívání a změny
Dokumentace se vyvíjí spolu se systémem Kramerius.  
Struktura i obsah se mohou postupně zpřesňovat a rozšiřovat.

## Scénáře a typické situace
Reálné návody napříč celým systémem:

- Zapojení knihovny do DNNT
- Nasazení nové produkční instance
- Migrace starých dat
