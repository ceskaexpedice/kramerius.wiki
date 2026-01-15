# Security Model – Kramerius

## Pro koho je tato stránka
Tato stránka je určena pro všechny, kdo chtějí pochopit **bezpečnostní principy Krameria**.  
Získáte přehled o tom, **jak systém zajišťuje autentizaci a autorizaci**, aniž byste museli znát detaily implementace.

---

## Základní principy

1. **Autentizace**
    - Kramerius používá centrální autentizační službu (např. Keycloak)
    - Každý uživatel se musí přihlásit před přístupem k systému
    - Podporována je víceúrovňová autentizace dle nasazení

2. **Autorizace**
    - Přístup k funkcím a datům je řízen **rolemi a oprávněními**
    - Role jsou definovány na úrovni systému, modulů a procesů
    - Každý uživatel má přiřazenou jednu nebo více rolí

3. **Role v systému**
    - **Čtenář** – prohlížení dokumentů, vlastní sbírky
    - **Kurátor / Knihovník** – správa sbírek, metadata
    - **Administrátor** – instalace, konfigurace, provoz
    - **Projektový manažer** – monitoring, plánování procesů
    - **Vývojář / Integrátor** – napojení modulů, API

4. **Principy bezpečnosti**
    - Minimální oprávnění: každý uživatel má jen potřebná práva
    - Separace rolí: administrativní a uživatelské funkce odděleny
    - Audit: systém loguje klíčové operace pro kontrolu a troubleshooting

---

## Jak se bezpečnost implementuje
- Všechny role se autentizují přes centrální IdP
- Autorizace probíhá na úrovni API, UI klientů a procesního frameworku
- Role definují, kdo má přístup k jednotlivým funkcím a datům

> Detailní návody a konkrétní konfigurace naleznete v:
> - [Guides – Security](Guides_Admin_Security.md)
> - [Reference – Security](Reference_Security.md)

---

## Kde pokračovat dál
- [Guides – Security](Guides_Admin_Security.md) – praktické scénáře a nastavení
- [Reference – Security](Reference_Security.md) – úplný seznam proměnných, tokenů a oprávnění
- [Getting Started – Administrátor](Getting_Started_Admin.md) – návrat na startovní stránku role

