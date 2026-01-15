# Instalace – Reference pro administrátora

## Pro koho je tato stránka
Administrátoři a DevOps, kteří potřebují **detailní technické parametry** pro nasazení Krameria.

---

## 1. Proměnné prostředí (Environment Variables)
| Proměnná | Popis | Příklad |
|----------|------|--------|
| `KRAMERIUS_CORE_PORT` | Port pro Tomcat Kramerius Core | `8080` |
| `KRAMERIUS_UI_PORT` | Port pro Admin UI klient | `8081` |
| `KRAMERIUS_DB_URL` | URL databáze | `jdbc:postgresql://db:5432/kramerius` |
| `KRAMERIUS_SOLR_URL` | URL Solr instance | `http://solr:8983/solr` |
| `KRAMERIUS_DEPLOYMENT_TYPE` | Typ nasazení | `docker-compose`, `kubernetes`, `on-premise` |

---

## 2. Konfigurace Docker Compose
- Soubory: `docker-compose.yml`, `.env`
- Popis služeb: Core, UI, Solr, Akubra, Process Framework
- Příkazy pro start, stop a update

---

## 3. Konfigurace Kubernetes
- Deploymenty a Services YAML
- Secrets a ConfigMaps
- Ingress / LoadBalancer
- Volby pro horizontální škálování

---

## 4. Doporučené postupy
- Oddělit test a produkci
- Zálohovat databázi a repository
- Kontrolovat logy všech komponent

---

## 5. Kde pokračovat dál
- [Guides – Instalace](Guides_Installation.md) – praktický návod
- [Getting Started – Administrátor](Getting_Started_Admin.md) – návrat na startovní stránku
