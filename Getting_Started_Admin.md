# Getting Started – Administrátor

## Pro koho je tato stránka
Tato stránka je určena pro **systémové administrátory** a IT pracovníky, kteří zajišťují instalaci, konfiguraci a provoz Krameria.  
Pokud nejste administrátor, doporučujeme použít příslušnou Getting Started stránku pro vaši roli.

---

## Co administrátor v Kramerius řeší
Administrátor zajišťuje:

- Instalaci a nasazení systému
- Konfiguraci komponent (Core, UI klienti, Akubra, Solr)
- Provoz a monitoring
- Aktualizace a zálohování
- Bezpečnost a správu přístupových práv

> Toto je **mentální checklist** – není to návod krok za krokem.

---

## Z čeho se systém skládá (admin pohled)
Administrátor potřebuje znát hlavní komponenty:

- **Kramerius Core** – Java/Tomcat aplikace s REST API
- **UI klienti** – Čtenářský a Admin klient
- **Akubra / Fedora repository** – úložiště dokumentů
- **Solr** – indexace a vyhledávání
- **Procesní framework** – plánování úloh a importů
- **Autentizace a autorizace** – Keycloak nebo jiný IdP

> Detailní nastavení a konfigurace je v sekci **Guides** a **Reference**.

---

## Podporované způsoby nasazení
- **Docker Compose** – doporučený start pro testování a rychlé spuštění
- **Kubernetes** – produkční prostředí s více uzly
- **On-premise instalace** – legacy prostředí

> Každý způsob má samostatný detailní návod v sekci **Guides → Instalace a deployment**.

---

## Bezpečnost a přístupová práva
Kramerius používá centrální autentizaci a jemnozrnný autorizační model.  
Administrátor by měl být obeznámen s **principy bezpečnosti**, než systém zpřístupní uživatelům:

- [Security Model](Core_Concepts_Security.md) – principy a role
- [Nastavení bezpečnosti (Admin Guide)](Guides_Admin_Security.md) – praktické scénáře

> **Pozor:** detailní proměnné, tokeny a endpointy patří do **Reference → Security**.

---

## Kde pokračovat dál (Next steps)
Po přečtení této stránky doporučujeme následující kroky:

1. [Instalace Krameria](Guides_Installation.md) – spuštění pomocí Docker Compose nebo Kubernetes
2. [Architektura systému](Architecture.md) – detailní pohled na komponenty a komunikaci
3. [Bezpečnostní model](Core_Concepts_Security.md) – principy a role
4. [Admin Client Guide](Guides_Admin_UI.md) – správa obsahu a uživatelů

