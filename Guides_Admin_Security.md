# Bezpečnost – Návody pro administrátora

## Pro koho je tato stránka
Tato stránka je určena pro **administrátory**, kteří chtějí správně nastavit bezpečnost Krameria.  
Pokud nejste administrátor, vraťte se na [Getting Started – Administrátor](Getting_Started_Admin.md).

---

## 1. Přihlášení a správa uživatelů
- Konfigurace připojení k centrálnímu IdP (např. Keycloak)
- Vytváření a správa uživatelských účtů
- Přiřazování rolí uživatelům
- Testování přihlášení do UI klientů

> Další detaily v [Reference – Security](Reference_Security.md)

---

## 2. Role a oprávnění
- Přehled základních rolí: čtenář, kurátor, admin, projektový manažer, vývojář
- Jak přiřadit práva k modulům a procesům
- Nastavení minimálních oprávnění (princip least privilege)

> Diagram rolí a přístupů naleznete v [Core Concepts – Security Model](Core_Concepts_Security.md)

---

## 3. Bezpečnostní scénáře
- **Nový uživatel**: registrace, role, první přihlášení
- **Audit přístupu**: kontrola logů a událostí
- **Revokace práv**: jak odebrat oprávnění uživateli nebo roli
- **Provozní kontrola**: kontrola správného nastavení API a UI klientů

> Každý scénář má odkaz na detailní návody v Reference.

---

## 4. Doporučené postupy
- Používejte centrální IdP pro všechny role
- Pravidelně kontrolujte přístupové logy
- Oddělujte administrativní a uživatelské role
- Minimální oprávnění pro každou roli

---

## 5. Kde pokračovat dál
- [Reference – Security](Reference_Security.md) – kompletní seznam proměnných, tokenů a oprávnění
- [Core Concepts – Security Model](Core_Concepts_Security.md) – koncepty a principy
- [Getting Started – Administrátor](Getting_Started_Admin.md) – návrat na startovní stránku role  

