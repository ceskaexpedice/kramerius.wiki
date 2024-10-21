## Práva v systému K7

Koncept práv v systému K7 vychází z práv v [K5](https://github.com/ceskaexpedice/kramerius/wiki/PravaK5), rozšířen je pouze o objekt licence.  Všechny informace o právech, licencích, dodatečných podmínkách jsou ukládány v servisní databázi Postgres SQL a situaci nejlépe vystihuje následující diagram:


```mermaid
classDiagram

    class RightCriterium {
        +evaluate(): EvaluatingResultState
    }

    class EvaluatingResultState {
        <<enumeration>>
        +TRUE
        +FALSE
        +NO_APPLICABLE
        +NEED_LOCK
    }

    class Right {
        +ID: int
        +role: Role
        +action: Action
    }

    class Role {
        +name: string
    }

    class Action {
        +name: string
    }

    class IPAddressFilter {
        +parameters: string[]
        +evaluate(): EvaluatingResultState
    }

    class CoverAndContentFilter {
        +evaluate(): EvaluatingResultState
    }

    class License {
        +license: string
        +parameters: string[]
        +evaluate(): EvaluatingResultState
    }

    class LicenseWithIPAddressFilter {
        +license: string
        +parameters: string[]
        +evaluate(): EvaluatingResultState
    }

    %% Inheritance relationships
    IPAddressFilter --|> RightCriterium
    CoverAndContentFilter --|> RightCriterium
    License --|> RightCriterium
    LicenseWithIPAddressFilter --|> RightCriterium

    %% Relationships
    Right --> Role : has
    Right --> Action : has
    Right --> RightCriterium : may have (0..1)

```

Právo reprezentováno vazbou mezi rolí a akcí, kterou se uživatel snaží vykonat. V tomto jednoduchém případě vždy platí, že uživatel má právo vykonat danou akci.  Vazba může být rozšířena o dodatečnou podmínky, ta pak dál specifikuje podmínky za kterých uživatel může danou akci vykonat. 


##Chráněné akce

* **A_READ**  
  Má právo číst konkrétní objekt.

* **A_PDF_READ**  
  Má právo využívat PDF resource.

* **A_DELETE**  
  Právo smazat záznam.

* **A_PROCESS_EDIT**  
  Spravovat všechny procesy; mazat a prohlížet logy.

* **A_PROCESS_READ**  
  Právo pro čtení procesů.

* **A_OWNER_PROCESS_EDIT**  
  Spravovat pouze vlastní procesy.

* **A_INDEX**  
  Spuštění indexeru na celý repozitář.

* **A_REBUILD_PROCESSING_INDEX**  
  Proces rebuild indexu.

* **A_IMPORT**  
  Právo pro import.

* **A_SET_ACCESSIBILITY**  
  Právo nastavovat příznak viditelnosti a licence.

* **A_EXPORT_CDK**  
  Export pro CDK.

* **A_STATISTICS**  
  Zobrazení statistik.

* **A_STATISTICS_EDIT**  
  Možnost mazat statistiky.

* **A_EXPORT_STATISTICS**  
  Exportování statistik třetím stranám.

* **A_EXPORT_REPLICATIONS**  
  Replikace - export.

* **A_IMPORT_REPLICATIONS**  
  Replikace - import.

* **A_RIGHTS_EDIT**  
  Editace práv pro všechny objekty kromě sbírek.

* **A_CRITERIA_READ**  
  Právo číst kritéria.

* **A_COLLECTIONS_READ**  
  Právo číst informace o kolekcích z administrátorského pohledu.

* **A_COLLECTIONS_EDIT**  
  Editace kolekcí, přidávání do kolekcí.

* **A_ABLE_TOBE_PART_OF_COLLECTION**  
  Právo být zařazen do kolekce.

* **A_GENERATE_NKPLOGS**  
  Spuštění NKP logů.

* **A_ROLES_EDIT**  
  Editace rolí.

* **A_ROLES_READ**  
  Čtení rolí.

* **A_ADMIN_READ**  
  Právo na čtení administrátorského rozhraní.

* **A_SDNNT_SYNC**  
  Synchronizace SDNNT.

* **A_OBJECT_EDIT**  
  Editace objektů.

* **A_ADMIN_API_SPECIFICATION_READ**  
  Čtení specifikace OpenAPI pro administraci.



