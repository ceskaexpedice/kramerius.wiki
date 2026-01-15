# Admin Client – Reference pro administrátora

## Pro koho je tato stránka
Administrátoři a DevOps, kteří potřebují **detailní technické parametry** pro Admin UI klienta.

---

## 1. Proměnné prostředí a konfigurace
| Proměnná | Popis | Příklad |
|----------|------|--------|
| `ADMIN_UI_PORT` | Port pro Admin UI klienta | `8081` |
| `ADMIN_UI_LOG_LEVEL` | Úroveň logování | `INFO`, `DEBUG` |
| `ADMIN_UI_SESSION_TIMEOUT` | Timeout relace (v minutách) | `30` |
| `ADMIN_UI_MAX_UPLOAD_SIZE` | Maximální velikost uploadu | `500MB` |

---

## 2. Přístup a oprávnění
- Admin UI respektuje role uživatelů (viz Security Model)
- Některé funkce jsou omezeny na administrátory
- Tokeny jsou validovány při každém requestu

---

## 3. Procesy a operace
- Import dokumentů: nastavení parametrů a kontrola stavu
- Hromadné delete/update: konfigurace a omezení
- Export metadat: formáty a oprávnění

> Detailní endpointy → [Reference – REST API](Reference_API.md)

---

## 4. Best practices
- Oddělit produkční a testovací prostředí
- Pravidelně kontrolovat logy a stav procesů
- Minimální oprávnění pro všechny uživatele

---

## 5. Kde pokračovat dál
- [Guides – Admin Client](Guides_Admin_UI.md) – praktické scénáře
- [Getting Started – Administrátor](Getting_Started_Admin.md) – návrat na startovní stránku  
