# REST API – Reference pro vývojáře a integrátory

## Pro koho je tato stránka
Vývojáři a integrátoři, kteří potřebují **úplný technický přehled REST API Krameria**.

---

## 1. Autentizace a tokeny
- JWT access tokeny pro každý request
- Refresh tokeny pro obnovení platnosti
- Scope a claimy určují oprávnění uživatele
- Ověřování tokenu na všech endpointách

---

## 2. Endpoints – Core
| Endpoint | Metoda | Role | Popis |
|----------|--------|------|-------|
| `/api/documents` | GET | Čtenář | Vyhledávání dokumentů |
| `/api/documents/{id}` | GET | Čtenář | Detail dokumentu |
| `/api/documents` | POST | Kurátor/Admin | Import nového dokumentu |

---

## 3. Endpoints – Process Framework
| Endpoint | Metoda | Role | Popis |
|----------|--------|------|-------|
| `/api/processes` | GET | Admin/PM | Seznam procesů |
| `/api/processes/{id}/start` | POST | Admin | Spuštění procesu |
| `/api/processes/{id}/status` | GET | Admin/PM | Stav procesu |

> Další endpointy viz kompletní Swagger/OpenAPI dokumentace projektu.

---

## 4. Endpoints – Akubra / Fedora
- Přístup k uloženým digitálním objektům
- Metadata CRUD
- Oprávnění dle role uživatele

---

## 5. Best practices
- Používat HTTPS pro všechny požadavky
- Minimální oprávnění pro tokeny
- Logovat chyby a auditovat operace
- Oddělit testovací a produkční tokeny

---

## 6. Kde pokračovat dál
- [Guides – REST API](Guides_Developer.md) – praktické scénáře a tipy
- [Core Concepts – Security Model](Core_Concepts_Security.md) – principy autentizace a rolí
- [Getting Started – Vývojář](Getting_Started_Developer.md) – návrat na startovní stránku
