## Získání informace o aktivním zámku

Vrací informace o přiděleném [zámku]([exkluzivním zámkem](https://github.com/ceskaexpedice/kramerius/wiki/Licence#z%C3%A1mky-u-licenc%C3%AD)) pro daného uživatele. 

```
 GET  ~/client/v7.0/locks/{hash}
```
<details>


| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `hash`          | identifikátor zámku                                                                                                  |    ✅  |




Status: 200 - v případě existence, 404 - v případě neexistence, 400 - v případě, že pid neodpovídá [regulárnímu výrazu](https://github.com/ceskaexpedice/kramerius/blob/master/rest/src/main/java/cz/incad/kramerius/rest/apiNew/ApiResource.java#L25) 


</details>


## Požádání/Refresh zámku
Získání informace o zámku s aktivním zaznamenáním, že je zámek používán.  Podmínkou je, že uživatel musí být přihlášený, musí mít zámek aktivní. 


```
 GET  ~/client/v7.0/locks/{hash}/refresh
```
<details>


| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `hash`          | identifikátor zámku                                                                                                  |    ✅  |


Příklad odpovědi: 

```json
{
    "maxTime": "2024-08-21T15:29:15.592705Z",
    "refreshedTime": "2024-08-21T12:42:35.592705Z",
    "tokenId": "02427359-3ddf-4094-ab61-4311def413c1",
    "refreshInterval": 20,
    "createdTime": "2024-08-21T12:42:35.592705Z",
    "username": "krameriusadmin"
}
```
</details>

## Uvolnění zámku
Uvolnění používaného zámku

```
 DELETE  ~/client/v7.0/locks/{hash}
```
<details>


| Parametr        | Význam                                                                                                               | Povinný
|-----------------|----------------------------------------------------------------------------------------------------------------------|---------|
| `hash`          | identifikátor zámku                                                                                                  |    ✅  |

</details>