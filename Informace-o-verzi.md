## Obecné informace

Umožnuje získat obecné informace o běžícím systému

```
 GET  ~/client/v7.0/info
```
<details>

_Dotaz nepožaduje žádné parametry._ <br>

Příklad odpovědi: 

```json
{
  "rightMsg": {
    "cs": "Tento dokument není veřejně přístupný.",
    "en": "This document is not public"
  },
  "instance": {
    "registr": "https://registr.digitalniknihovna.cz/library/mzk",
    "acronym": "mzk"
  },
  "pdfMaxRange": "80",
  "version": "7.0.35",
  "indexerVersion": 19,
  "hash": "38afc320e39ecdfd3c1fca378ddc67a0f8208758"
}
```

Význam jednotlivých klíčů: 

| **Klíč**          | **Popis**                                        | **Datový typ**  |
|-------------------|--------------------------------------------------|-----------------|
| `rightMsg`        | Objekt obsahuje zprávy o nedostupnosti - **Deprecated - V příštích verích nebude přítomno**                   | Objekt          |
| `rightMsg.cs`     | Česká verze zprávy  - **Deprecated**                              | Řetězec         |
| `rightMsg.en`     | Anglická verze zprávy  - **Deprecated**                           | Řetězec         |
| `instance`        | Informace o instanci                              | Objekt          |
| `instance.registr`| URL registru do registru kramériů                                     | Řetězec         |
| `instance.acronym`| Zkratka digitální knihovny, musí korespondovat s registrem                           | Řetězec         |
| `pdfMaxRange`     | Maximální rozsah stran při generování PDF                 | Řetězec         |
| `version`         | Verze aplikace                                    | Řetězec         |
| `indexerVersion`  | Verze indexeru                                    | Číslo           |
| `hash`            | Hash posledního komitu ve verzi                        | Řetězec         |


[[Návratové kódy:|Kramerius-REST-API-verze-7.0#Návratové kódy]] 200


</details>

