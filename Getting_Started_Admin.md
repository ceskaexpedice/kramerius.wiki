# Getting Started – Administrátor

Tato stránka slouží jako **úvodní rozcestník pro systémové administrátory a IT pracovníky**, kteří zajišťují instalaci, konfiguraci a provoz platformy Kramerius.

Nejde o detailní návody, ale o **orientační přehled** toho:
- za co administrátor v Krameriovi odpovídá
- jaké komponenty musí znát
- kam pokračovat pro detailní informace

---

## Pro koho je tato stránka

Určeno pro **administrátory systému Kramerius**, kteří:
- instalují a nasazují systém
- konfigurují jednotlivé komponenty
- zajišťují provoz, monitoring a aktualizace
- odpovídají za bezpečnost a integrace

Pokud pracujete primárně s obsahem (sbírky, metadata, procesy), použijte **Getting Started – Kurátor**.

---

## Role administrátora v Kramerius

Administrátor v Krameriovi typicky řeší:

- instalaci a nasazení systému
- konfiguraci jednotlivých komponent
- provoz a dohled nad systémem
- aktualizace, zálohování a obnovu
- nastavení bezpečnosti a integrací

> Tato stránka slouží jako mentální checklist, nikoli jako návod krok za krokem.

---

## S jakými částmi systému administrátor pracuje

Z pohledu administrátora se Kramerius skládá z těchto klíčových komponent:

### Kramerius Core
- centrální Java aplikace běžící v **Tomcatu**
- poskytuje **REST API** a integrační rozhraní

---

### UI klienti
- **UI klient pro čtenáře**
- **Admin Client** pro správu systému a obsahu

Administrátor zajišťuje jejich:
- nasazení
- konfiguraci
- propojení s backendem

---

### Repository (Akubra / Fedora)
- úložiště digitálních objektů
- struktura a fyzické uložení dat

Administrátor řeší:
- konfiguraci
- kapacitu
- zálohování

---

### Solr
- indexace a vyhledávání
- výkon a dostupnost vyhledávání

---

### Procesní framework
- plánování a běh dávkových procesů
- technický provoz procesů (ne jejich obsah)

---

### Autentizace a autorizace
- centrální autentizace (např. **Keycloak** nebo jiný IdP)
- autorizační model založený na rolích

---

## Podporované způsoby nasazení

Kramerius lze provozovat různými způsoby podle prostředí:

- **Docker Compose**  
  Doporučený způsob pro lokální běh, testování a menší instalace.

- **Kubernetes**  
  Produkční prostředí s vysokou dostupností a škálovatelností.

- **On-premise instalace**  
  Tradiční instalace bez kontejnerizace (legacy scénáře).

➡️ Detailní postupy najdete v sekci **Guides → Instalace a deployment**.

---

## Bezpečnost a přístupová práva

Kramerius používá **centrální autentizaci** a **jemnozrnný autorizační model**.

Administrátor by měl rozumět:
- základním bezpečnostním principům platformy
- vazbě mezi rolemi, uživateli a obsahem
- integraci s externím IdP

Doporučené čtení:
- [Security Model](Core_Concepts_Security.md) – koncepty a role
- [Nastavení bezpečnosti](Guides_Admin_Security.md) – praktické scénáře

> Detailní proměnné, endpointy a konfigurační klíče patří do **Reference → Security**.

---

## Jak pokračovat dál

Po seznámení se s touto stránkou doporučujeme pokračovat:

1. [Instalace Krameria](Guides_Installation.md) – první spuštění a základní konfigurace
2. [Architektura systému](Architecture.md) – detailní pohled na komponenty a jejich komunikaci
3. [Bezpečnostní model](Core_Concepts_Security.md) – role a oprávnění
4. [Admin Client Guide](Guides_Admin_UI.md) – správa systému a obsahu

---

## Co tato stránka nepokrývá

Tato stránka:
- neobsahuje detailní instalační postupy
- neřeší správu obsahu a sbírek
- nenahrazuje detailní dokumentaci jednotlivých komponent

Slouží jako **vstupní bod do dokumentace pro roli administrátora**.
