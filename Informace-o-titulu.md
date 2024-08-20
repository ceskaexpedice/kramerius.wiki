API umožňuje získávat potřebné informace o titulu důležité pro zobrazení.

### Existence dokumentu

```
 HEAD  ~/search/api/client/v7.0/items/{pid}
```

Dotaz na existenci pidu v interním repozitáři **akubra**. 

<details>

| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `pid`           | PID dotazovaného objektu                                                                                  |    ✅  |


Status: 200 - v případě existence, 404 - v případě neexistence, 400 - v případě, že pid neodpovídá [regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25) 

</details>


### Informace pidu pro zobrazení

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


Status: 200 - v případě existence, 404 - v případě neexistence, 400 - v případě, že pid neodpovídá [regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25) 


</details>


### Informace o struktuře

```
 GET  ~/search/api/client/v7.0/items/{pid}/info/structure
```

Vrací informace o struktuře objektu tak jak je uložený v `akubře` a `processing indexu`


### Existence metadat

```
 HEAD  ~/search/api/client/v7.0/items/{pid}/metadata/{format}
```
<details>

Parametry dotazu:

| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `pid`           | PID dotazovaného objektu                                                                                             |    ✅  |
| `format`        | Dotazovaný formát, možné hodnoty jsou `mods`, `dc`                                                                   |    ✅  |


Status: 200 - v případě existence, 404 - v případě neexistence, 400 - v případě, že pid neodpovídá [regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25) 

</details>


### Získání metadat 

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


### Existence OCR 

```
 HEAD  ~/search/api/client/v7.0/items/{pid}/ocr/{type}
```

<details>

Parametry dotazu:

| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `pid`           | PID dotazovaného objektu                                                                                             |    ✅  |
| `type`          | Typ ocr. Možné hodnoty `text`, `alto`                                                                                |    ✅  |


Status: 200 - v případě existence, 404 - v případě neexistence, 400 - v případě, že pid neodpovídá [regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25)  nebo 403 v případě, že uživatel nemá práva získat data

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


### Existence plného obrázu, IMG_FULL

```
 HEAD  ~/search/api/client/v7.0/items/{pid}/image
```
<details>
Status: 200 - v případě existence, 404 - v případě neexistence, 400 - v případě, že pid neodpovídá [regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25)  nebo 403 v případě, že uživatel nemá práva získat data
</details>

### Získání plného obrázu, IMG_FULL

```
 GET  ~/search/api/client/v7.0/items/{pid}/image
```
<details>

Získání plného obrazu z datového streamu `IMG_FULL`. V případě, že data jsou ve formátu [JPEG 2000](https://en.wikipedia.org/wiki/JPEG_2000) případně 
 [DJVU](https://en.wikipedia.org/wiki/DjVu) dochází ke konverzi na typ `image/jpeg` 

Status: 200 - v případě existence, 404 - v případě neexistence, 400 - v případě, že pid neodpovídá [regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25)  nebo 403 v případě, že uživatel nemá práva získat data

</details>
