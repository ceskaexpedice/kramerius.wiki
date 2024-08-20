API umožňuje získávat potřebné informace o titulu důležité pro zobrazení.

```
 HEAD  ~/search/api/client/v7.0/items/{pid}
```

Dotaz na existenci pidu v interním repozitáři akubra. Vrací http status 200 v případě, že objekt existuje, 404 v případě neexistence, 400 v případě, že parametr pid neodpovídá [regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25) 
