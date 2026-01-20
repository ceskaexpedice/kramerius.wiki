# Core Concepts – Security

Tato stránka popisuje základní principy **aplikační bezpečnosti** v Krameriovi, se zaměřením na **uživatele, role a autentizaci**. Neřeší bezpečnost infrastruktury ani operačního systému.

---

## Uživatelská identita

- **Uživatel** je člověk, který se přihlašuje do systému Kramerius.
- Uživatelé mohou být **interní** (spravovaní přímo Keycloakem v dané knihovně) nebo **federovaní** přes SAML z jiné knihovny.
- Přihlášení probíhá přes **Keycloak** (IdP), který ověřuje identitu a vygeneruje autentizační token (např. JWT).

### Login flow – přehled
1. Uživatel si vybere knihovnu / instanci Krameria.
2. Zadá přihlašovací údaje (interní nebo přes SAML federaci).
3. Keycloak ověří identitu.
4. Vygeneruje token, který obsahuje seznam rolí uživatele.
5. Token se používá pro autorizaci volání Kramerius Core a dalších komponent.


> **Místo pro diagram login flow a federace mezi knihovnami**  
> *(vložit obrázek zde, např. `login_flow.png`)*
> 

---

## Role

- Role v Kramerius **neodpovídají rolím z dokumentace typu „kurátor / admin / vývojář“**, které slouží pro orientaci v Guides a Getting Started.
- Role jsou **technické Keycloak role**, např.:
   - `common-users` – anonymní / nepřihlášený uživatel
   - `krameriusAdmin` – administrátor platformy
   - další role definované v Keycloak
- Kramerius Core si **eviduje role z tokenu** a používá je k vyhodnocení oprávnění k obsahu, procesům a funkcím.

---

## Vyhodnocení oprávnění (overview)

1. Klient posílá token při každém volání API nebo při použití Admin Clienta.
2. Core ověří platnost tokenu a načte seznam rolí.
3. Na základě rolí Core určí, ke kterým funkcím, datům a procesům má uživatel přístup.
4. Role jsou technický základ pro **RBAC** (role-based access control).

> Další detaily o tom, jak se role mapují na tabulky oprávnění a jak probíhá vyhodnocení, budou doplněny postupně.

---

## Další kroky

Pro pochopení **jak jsou oprávnění vyhodnocována** podle role, licence a dalších kritérií viz:

- [Práva a vyhodnocování akcí](Core_Concepts_Permissions.md)
- [Guides – Administrátor](Guides_Admin_Security.md)
