# Kramerius – Domovská stránka

## Co je Kramerius
Kramerius je modulární platforma pro digitální knihovny.  
Umožňuje spravovat a zpřístupňovat naskenované knihy a dokumenty, které jsou ukládány v **Akubra repository** ve formátu **Fedora**.  
Jádro Krameria běží jako **Java aplikace v Tomcatu** a poskytuje **REST API**.  
Pro uživatele jsou k dispozici dva hlavní klienti:
- **Čtenářský UI** – pro prohlížení a čtení dokumentů
- **Admin UI** – pro správu obsahu a uživatelů

Platforma využívá i externí komponenty, například **Solr** pro indexaci dokumentů a **procesní framework** pro plánování úloh (např. import, hromadné operace).

---

## Jak Kramerius funguje
![Diagram architektury Krameria](architektura.png)
*(Jednoduchý diagram zobrazující Core, UI klienty, Akubra, Solr a procesní framework)*

---

## Vyber si svoji roli
Kramerius slouží různým typům uživatelů. Vyber si, kdo jsi, a začni správnou cestou:

- **Knihovník / Kurátor**  
  Spravuj digitální sbírky a metadata.  
  [Getting Started – Kurátor](Getting_Started_Curator.md)

- **Administrátor**  
  Instaluj, konfiguruj a provozuj Kramerius.  
  [Getting Started – Administrátor](Getting_Started_Admin.md)

- **Vývojář**  
  Napoj se na API, vyvíjej moduly a integrace.  
  [Getting Started – Vývojář](Getting_Started_Developer.md)

---

## Prozkoumej platformu dále
Pokud chceš jít hlouběji nebo nezáleží ti na roli, můžeš pokračovat přímo do těchto sekcí:

- [Core Concepts](Core_Concepts.md) – základní pojmy a principy
- [Architecture](Architecture.md) – jak je systém postaven a jak spolu komponenty komunikují
- [Modules](Modules.md) – přehled modulů a jejich účel
- [Guides](Guides.md) – scénáře a návody pro provoz a integraci
- [Reference](Reference.md) – technické detaily a API

---

## Další informace
- [Projekt a Governance](Project.md) – informace o financování, verzích a správě projektu
- [Contributing](Contributing.md) – jak přispívat do dokumentace a kódu

