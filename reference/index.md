# Reference

Tato část dokumentace slouží jako **kompletní referenční popis systému Kramerius 7**.
Obsahuje přesné definice pojmů, rozhraní a konfiguračních možností systému.

Reference **není návod** – neposkytuje postupy krok za krokem.
Pro instalační a provozní scénáře viz sekci *Guides*.

---
## Deployment Reference
- [Docker compose](Security/Users.md)
- 
## Security Reference

Formální popis bezpečnostního modelu Kramerius 7.

- [Users](Security/Users.md) - (jwt claims)
- [Roles](Security/Roles.md)
- [Licenses](Security/Licenses.md)
- [Security Actions](Security/Actions.md)
- [Authorization Model](Security/Authorization.md)

---

## Configuration Reference

Kompletní přehled všech konfiguračních parametrů systému.

- [Core configuration](Configuration/Core.md)
- [Search configuration](Configuration/Search.md)
- [Indexer configuration](Configuration/Indexer.md)
- [Storage & Akubra configuration](Configuration/Storage.md)
- [Hazelcast configuration](Configuration/Hazelcast.md)

---

## Index & Search

Detailní popis vyhledávací infrastruktury.

- [Solr core](Search/SolrCore.md)
- [Solr cloud](Search/SolrCloud.md)
- [Shard strategy](Search/Sharding.md)

---

## Storage & Repository

- [Akubra repository](Storage/Akubra.md)
- [Filesystem layout](Storage/Filesystem.md)

---

## Plugin & Process Model

- [Plugins](Plugins/Plugins.md)
- [Profiles](Plugins/Profiles.md)
- [Processes](Plugins/Processes.md)

---

## External Interfaces

- [REST API](Interfaces/REST.md)
- [OAI-PMH](Interfaces/OAI.md)
