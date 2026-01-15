# Instalace a nasazení Krameria

## Pro koho je tato stránka
Tato stránka je určena pro **administrátory** a DevOps, kteří chtějí Kramerius **nainstalovat a provozovat**.  
Pokud hledáte pouze principy systému, vraťte se na [Getting Started – Administrátor](Getting_Started_Admin.md).

---

## 1. Podporované způsoby nasazení
- **Docker Compose** – rychlý start a testování
- **Kubernetes** – produkční prostředí
- **On-premise instalace** – legacy instalace

> Každý způsob má samostatný detailní návod v Reference.

---

## 2. Postup instalace – Docker Compose
- Stáhnout repozitář s docker-compose.yml
- Upravit env proměnné (viz [Reference – Instalace](Reference_Installation.md))
- Spustit příkaz: `docker-compose up -d`
- Ověřit běh služeb přes `/health` endpointy

---

## 3. Postup instalace – Kubernetes
- Příprava namespace a secretů
- Nasazení deploymentů a services
- Konfigurace Ingress / LoadBalancer
- Ověření běhu komponent

> Detailní parametry, tajné klíče a configmapy viz [Reference – Instalace](Reference_Installation.md)

---

## 4. Doporučené postupy
- Používat doporučené image verze
- Oddělit testovací a produkční prostředí
- Monitorovat logy a zdraví služeb

---

## 5. Kde pokračovat dál
- [Reference – Instalace](Reference_Installation.md) – úplné proměnné, parametry, konfigurační soubory
- [Getting Started – Administrátor](Getting_Started_Admin.md) – návrat na startovní stránku
