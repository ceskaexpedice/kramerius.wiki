* Okdkaz na práva - práva v K7
* Sekvence diagram přístupu k tokenu
* Keycloak - nastavení a přístupy
* EDuid federace 
* DNNT 


***
Diagram získání jwt tokenu

```mermaid
sequenceDiagram
    participant Uživatel
    participant Klient
    participant JádroKrameria
    participant Keycloak

    Uživatel->>Klient: Požadavek na přihlášení
    Klient->>JádroKrameria: Požadavek na autentizaci
    JádroKrameria->>Keycloak: Přesměrování na Keycloak
    Uživatel->>Keycloak: Zadání přihlašovacích údajů
    Keycloak-->>Uživatel: Přesměrování zpět na Klient s ID parametrem
    Uživatel->>Klient: Předání ID parametru
    Klient->>JádroKrameria: Požadavek na token s ID parametrem
    JádroKrameria-->>Klient: Odpověď s tokenem
    Klient-->>Uživatel: Přístup k tokenu
