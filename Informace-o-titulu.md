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
