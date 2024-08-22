API umožňuje získávat potřebné informace o titulu důležité pro zobrazení.


[Dotazy na obecné informace](#dotazy-na-obecné-informace)<br>
[Dotazy na metadata](#dotazy-na-metadata)<br>
[Dotazy na OCR data](#dotazy-na-ocr-data)<br>
[Dotazy na obrazová data](#dotazy-na-obrazová-data)<br>
[Dotazy na audio data](#dotazy-na-audio-data)<br>

[Specifické pro sbírky - dotaz na seznam výstřižků](#endpointy-p%C5%99%C3%ADtomn%C3%A9-v-p%C5%99%C3%ADpad%C4%9B-specifick%C3%A9ho-modelu)


### Dotazy na obecné informace

#### Existence dokumentu

```
 HEAD  ~/search/api/client/v7.0/items/{pid}
```

Dotaz na existenci pidu v interním repozitáři **akubra**. 

<details>

| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `pid`           | PID dotazovaného objektu                                                                                  |    ✅  |

[[Návratové kódy:|Kramerius-REST-API-verze-7.0#Návratové kódy]] 200, 400, 404

400 - v případě, že pid neodpovídá [regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25) 

</details>


#### Informace pidu pro zobrazení

```
 GET  ~/search/api/client/v7.0/items/{pid}/info
```

Vrací veškeré informace o dokumentu potřebné pro zobrazení. 


<details>

Parametry dotazu:

| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `pid`           | PID dotazovaného objektu                                                                                             |    ✅  |



Odpověď může vypadat následovně: 


```json
{
    "image": {
        "type": "tiles"
    },
    "providedByLicenses": [],
    "data": {
        "image": {
            "preview": true,
            "thumb": true,
            "full": true
        },
        "metadata": {
            "mods": true,
            "dc": true
        },
        "audio": {
            "mp3": false,
            "wav": false,
            "ogg": false
        },
        "ocr": {
            "text": true,
            "alto": true
        }
    },
    "accessibleLocks": []
}
```
Popis jednotlivých klíčů v odpovědi:

| Klíč                 | Datový typ | Popis                                                                 |
|----------------------|------------|-----------------------------------------------------------------------|
| `image`              | Objekt     | Obsahuje informace o obrazu.                                          |
| `image.type`         | Řetězec    | Typ obrázku. Možné hodnoty `tiles`, `image/jp2`, `image/jpeg`.      |
| `providedByLicenses` | Pole       | Pole. Obsahuje seznam licencí, které dle kterých se dílo poskytuje pro právě přihlášeného uživatele. (Identifikováneho pomocí `Access tokenu`)    |
| `data`               | Objekt     | Informace o dostupnosti dat, obrázků, ocr, alta, audio souborů atd.. |
| `data.image.preview` | Boolean    | Indikuje, zda je k dispozici střední náhled obrázku (`true`/`false`).          |
| `data.image.thumb`   | Boolean    | Indikuje, zda je k dispozici miniatura obrázku (`true`/`false`).       |
| `data.image.full`    | Boolean    | Indikuje, zda je k dispozici obrázek v plné velikosti (`true`/`false`).|
| `data.metadata.mods` | Boolean    | Indikuje, zda jsou dostupná metadata ve formátu BIBLIO_MODS (`true`/`false`). |
| `data.metadata.dc`   | Boolean    | Indikuje, zda jsou dostupná metadata ve formátu Dublin core (`true`/`false`).
| `data.metadata.dc`   | Boolean    | Indikuje, zda jsou dostupná metadata ve formátu DC (`true`/`false`).   |
| `data.audio.mp3`     | Boolean    | Indikuje, zda je k dispozici audio ve formátu MP3 (`true`/`false`).    |
| `data.audio.wav`     | Boolean    | Indikuje, zda je k dispozici audio ve formátu WAV (`true`/`false`).    |
| `data.audio.ogg`     | Boolean    | Indikuje, zda je k dispozici audio ve formátu OGG (`true`/`false`).    |
| `data.ocr.text`      | Boolean    | Indikuje, zda je k dispozici OCR výstup ve formátu text (`true`/`false`).|
| `data.ocr.alto`      | Boolean    | Indikuje, zda je k dispozici OCR výstup ve formátu ALTO (`true`/`false`).|
| `accessibleLocks`    | Pole       | Pole indikuje dostupné zámky. Vyplňuje se v případě, že je objekt chráněn licencí a zámkem.  TODO: Odkaz na licence|


Na jednotlivé části se lze dotazovat samostatně. Viz: 


```
 GET  ~/search/api/client/v7.0/items/{pid}/info/data
 GET  ~/search/api/client/v7.0/items/{pid}/info/providedByLicenses
 GET  ~/search/api/client/v7.0/items/{pid}/info/image

```

Pokud je dílo chráněno [exkluzivním zámkem](https://github.com/ceskaexpedice/kramerius/wiki/Licence#z%C3%A1mky-u-licenc%C3%AD) a přihlášený uživatel má možnost konzumovat takovou licenci, pak v odpovědi v klíči `accessibleLocks` objeví možnosti získat takový zámek. Příklad takové odpovědi: 

```json
{
    "image": {
        "type": "none"
    },
    "providedByLicenses": [],
    "data": {
        "image": {
            "preview": false,
            "thumb": false,
            "full": false
        },
        "metadata": {
            "mods": true,
            "dc": true
        },
        "audio": {
            "mp3": false,
            "wav": false,
            "ogg": false
        },
        "ocr": {
            "text": false,
            "alto": false
        }
    },
    "accessibleLocks": [
        {
            "right": {
                "license": "inovatika_licence_zamek",
                "id": 50
            },
            "type": "RULE",
            "hash": "c773508668f435cb8dec9f5448d0ea78"
        }
    ]
}
```

[[Návratové kódy:|Kramerius-REST-API-verze-7.0#Návratové kódy]] 200, 400, 404

400 - v případě, že pid neodpovídá 
[regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25) 


</details>


#### Informace o struktuře

```
 GET  ~/search/api/client/v7.0/items/{pid}/info/structure
```

Vrací informace o struktuře objektu tak, jak je uložený v `akubře` a `processing indexu`.

<details>

Příklad odpovědi:

```json
{
  "children": {
    "own": [
      {
        "pid": "uuid:e2de5fb1-2941-44a7-977a-748926b65600",
        "relation": "hasItem"
      },
      {
        "pid": "uuid:e5e6a777-1de9-4494-9369-6acedd6e7986",
        "relation": "hasItem"
      },
      {
        "pid": "uuid:e3cced1d-71f4-44fb-87f3-dd4d612fbfb3",
        "relation": "hasItem"
      },
      {
        "pid": "uuid:f378fe14-0286-4d82-9661-e54009944f72",
        "relation": "hasItem"
      },
      {
        "pid": "uuid:d1540f99-b628-4747-a842-d0b95c0b9972",
        "relation": "hasItem"
      },
     ....
    ],
    "foster": []
  },
  "model": "periodicalvolume",
  "parents": {
    "own": {
      "pid": "uuid:06011240-a943-4efe-9f89-6707453b5f3d",
      "relation": "hasVolume"
    },
    "foster": [
      {
        "pid": "uuid:bcc986fc-7ec8-47eb-b585-121e48f7bd02",
        "relation": "contains"
      }
    ]
  }
}
```

Popis jednotlivých klíčů v odpovědi:


| Klíč                    | Datový typ | Popis                                                                 |
|-------------------------|------------|-----------------------------------------------------------------------|
| `children`              | Objekt     | Obsahuje informace o potomcích objektu.                               |
| `children.own`          | Pole       | Seznam vlastních potomků objektu s jejich `pid` a `relation`.         |
| `children.own[].pid`    | Řetězec    | Jedinečný identifikátor potomka (PID).                                |
| `children.own[].relation`| Řetězec   | Typ vztahu k potomkovi             |
| `children.foster`       | Pole       | Pole nevlastních potomků.                                             |
| `model`                 | Řetězec    | Typ modelu  "monograph", "periodical", atd..                 |
| `parents`               | Objekt     | Obsahuje informace o rodičích objektu.                                |
| `parents.own`           | Objekt     | Informace o vlastním rodiči objektu s jeho `pid` a `relation`.        |
| `parents.own.pid`       | Řetězec    | Jedinečný identifikátor rodiče (PID).                                 |
| `parents.own.relation`  | Řetězec    | Typ vztahu k rodiči.              |
| `parents.foster`        | Pole       | Seznam nevlastních rodičů objektu s jejich `pid` a `relation`.  Sbírky,články, atd...     |
| `parents.foster[].pid`  | Řetězec    | Jedinečný identifikátor nevlastního rodiče (PID).                    |
| `parents.foster[].relation` | Řetězec| Typ relace .                                                        |


</details>

***

### Dotazy na metadata

#### Existence metadat

```
 HEAD  ~/search/api/client/v7.0/items/{pid}/metadata/{format}
```
<details>

Parametry dotazu:

| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `pid`           | PID dotazovaného objektu                                                                                             |    ✅  |
| `format`        | Dotazovaný formát, možné hodnoty jsou `mods`, `dc`                                                                   |    ✅  |


[[Návratové kódy:|Kramerius-REST-API-verze-7.0#Návratové kódy]] 200, 400, 404
400 - v případě, že pid neodpovídá [regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25) 

</details>


#### Získání metadat 

```
 GET  ~/search/api/client/v7.0/items/{pid}/metadata/{format}
```

<details>

Parametry dotazu:

| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `pid`           | PID dotazovaného objektu                                                                                             |    ✅  |
| `format`        | Dotazovaný formát, možné hodnoty jsou `mods`, `dc`                                                                   |    ✅  |


Vrací metadata ve formátu [BIBLIO_MODS](https://www.loc.gov/standards/mods/mods-guidance.html), případně ve formátu [DC](https://www.dublincore.org/specifications/dublin-core/)


Status: 200 - v případě správné odpovědi, 404 - v případě neexistence, 400 - v případě, že pid neodpovídá [regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25) 

</details>

***
### Dotazy na OCR data

#### Existence OCR 

```
 HEAD  ~/search/api/client/v7.0/items/{pid}/ocr/{type}
```

<details>

Parametry dotazu:

| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `pid`           | PID dotazovaného objektu                                                                                             |    ✅  |
| `type`          | Typ ocr. Možné hodnoty `text`, `alto`                                                                                |    ✅  |


[[Návratové kódy:|Kramerius-REST-API-verze-7.0#Návratové kódy]] 200, 400, 404
400 - v případě, že pid neodpovídá [regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25)  nebo 403 v případě, že uživatel nemá práva získat data

</details>

### Získání OCR dat 

```
 GET  ~/search/api/client/v7.0/items/{pid}/ocr/{type}
```

<details>

| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `pid`           | PID dotazovaného objektu                                                                                             |    ✅  |
| `type`          | Typ ocr. Možné hodnoty `text`, `alto`                                                                                |    ✅  |



Vrací TEXT OCR případně ALTO. 


Status: 200 - v případě správné odpovědi, 404 - v případě neexistence, 400 - v případě, že pid neodpovídá [regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25)  nebo 403 v případě, že uživatel nemá práva získat data

</details>

***

### Dotazy na obrazová data

#### Existence plného obrazu, IMG_FULL

```
 HEAD  ~/search/api/client/v7.0/items/{pid}/image
```
<details>
[[Návratové kódy:|Kramerius-REST-API-verze-7.0#Návratové kódy]] 200, 400, 404
400 - v případě, že pid neodpovídá 
[regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25)  nebo 403 v případě, že uživatel nemá práva získat data
</details>

#### Získání plného obrazu, IMG_FULL

```
 GET  ~/search/api/client/v7.0/items/{pid}/image
```
<details>

| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `pid`           | PID dotazovaného objektu                                                                                             |    ✅  |


Získání plného obrazu z datového streamu `IMG_FULL`. V případě, že data jsou ve formátu [JPEG 2000](https://en.wikipedia.org/wiki/JPEG_2000) případně 
 [DJVU](https://en.wikipedia.org/wiki/DjVu) dochází ke konverzi na typ `image/jpeg` 

Status: 200 - v případě existence, 404 - v případě neexistence, 400 - v případě, že pid neodpovídá 
[regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25)  nebo 403 v případě, že uživatel nemá práva získat data

</details>

#### Získání náhledů 

```
 GET  ~/search/api/client/v7.0/items/{pid}/image/{type}
```

<details>

| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `pid`           | PID dotazovaného objektu                                                                                             |    ✅  |
| `type`          | Typ náhledu. Možné hodnoty `preview` (pro stream IMG_PREVIEW) nebo `thumb` (pro stream IMG_THUMB)                        |    ✅  |


Získání náhledu středního `IMG_PREVIEW` a malého `IMG_THUMB`. 

[[Návratové kódy:|Kramerius-REST-API-verze-7.0#Návratové kódy]] 200, 400, 404
400 - v případě, že pid neodpovídá 
[regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25)  nebo 403 v případě, že uživatel nemá práva získat data. Poznámka: 403 je možno dostat pouze v případě středního náhledu, malý náhled je dostupný vždy

</details>


***

### Dotazy na audio data

#### Dotaz na existenci audiostreamu

```
 HEAD  ~/search/api/client/v7.0/items/{pid}/audio/{type}
```
<details>


| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `pid`           | PID dotazovaného objektu                                                                                             |    ✅  |
| `type`          | Typ audiostreamu. Možné hodnoty  `mp3`,`ogg`, `wav`                                                                  |    ✅  |

[[Návratové kódy:|Kramerius-REST-API-verze-7.0#Návratové kódy]] 200, 400, 404
400 - v případě, že pid neodpovídá 
[regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25)  nebo 403 v případě, že uživatel nemá práva získat data. 

</details>

#### Získání audiostreamu

```
 GET ~/search/api/client/v7.0/items/{pid}/audio/{type}
```
<details>

U audio streamu lze získat  rozsah dat pomocí hlavičky `Range`, viz https://www.rfc-editor.org/rfc/rfc9110.html#name-range-requests 

| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `pid`           | PID dotazovaného objektu                                                                                             |    ✅  |
| `type`          | Typ audiostreamu. Možné hodnoty  `mp3`,`ogg`, `wav`                                                                  |    ✅  |


[[Návratové kódy:|Kramerius-REST-API-verze-7.0#Návratové kódy]] 200, 400, 404
400 - v případě, že pid neodpovídá [regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25)  nebo 403 v případě, že uživatel nemá práva získat data

</details>


***

### Endpointy přítomné v případě specifického modelu

#### Sbírky, získání výstřižků
 

```
 GET ~/search/api/client/v7.0/items/{pid}/collection/cuttings
```
<details>


| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `pid`           | PID dotazovaného objektu/sbírky                                                                                      |    ✅  |


Příklad odpovědi: 

```json
[
  {
    "thumb": "IMG_0514EF172485DC7BFD7E975B02B7FC21",
    "name": "Zar",
    "description": "Zar",
    "url": "https://k7.inovatika.dev/uuid/uuid:48f84987-3921-11ef-a7a7-001b63bd97ba?bb=659,179,2467,1143"
  },
  {
    "thumb": "IMG_DC6159E55D315F81A3D9FF89C9B8A6A6",
    "name": "Pardubice",
    "description": "Pardubice",
    "url": "https://k7.inovatika.dev/uuid/uuid:48f8709e-3921-11ef-a7a7-001b63bd97ba?bb=509,172,3050,2283"
  }
]
```

Viz https://github.com/ceskaexpedice/kramerius-admin-client/wiki/Administrace-p%C5%99ehled#v%C3%BDst%C5%99i%C5%BEky

Význam jednotlivých klíčů v odpovědi:

| Klíč                    | Datový typ | Popis                                                                 |
|-------------------------|------------|-----------------------------------------------------------------------|
| `thumb`                 | Řetězec    | Název datového streamu, kde je generovaný náhled                      |
| `name`                  | Řetězec    | Název výstřižku                                                       |
| `description`           | Řetězec    | Pppisek                                                               |
| `url`                   | Řetězec    | Url k generovanému náhledu                                            |


[[Návratové kódy:|Kramerius-REST-API-verze-7.0#Návratové kódy]] 200, 400, 404
400 - v případě, že pid neodpovídá [regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25)  nebo 403 v případě, že uživatel nemá práva získat data

</details>


