# Úvod 

Článek popisuje zapojení digitální knihovny K7 ddo režimu DNNT. Popisovaná verze: 

## Licence

Ve verzi K7 se upustilo od názvosloví `dnnt značky` a nahradili ji `licence` v obecnějším slova smyslu. Veškeré přístupy na chráněná i nechráněná díla jsou řízeny licencí.  Na základě rozdhodnutí vývojového týmu se rozeznávají dva typy licencí: 

### Globální licence
Globální licence mají působnost po celé ČR a měly by být definovány a interpretovány stejně.  Všechny globální licence jsou definovány [zde](https://github.com/ceskaexpedice/kramerius/wiki/Licence) a jsou přítomny ve standardní distribuci krameria. Mezi globální licence patří i licence 

* [dnnto](https://github.com/ceskaexpedice/kramerius/wiki/DNNT-online-licence)
* [dnntt](https://github.com/ceskaexpedice/kramerius/wiki/DNNT-termin%C3%A1lov%C3%A1-licence)

Poznámka: Od 1.1.2024 by měl 

### Lokální licence

Slouží k tomu aby si jednotlivé instituce mohly definovat vlastní licencea je vždy prefixovaná zkratkou knihovny.  Příklad: `knav_VIP` případně `mzk_public-muo`,`mzk_public-contract`.  

Licence jsou vidět v administračním rozhrání na následující cestě: 

**Správa oprávnění** &#8658; **Licence**

![image](https://github.com/ceskaexpedice/kramerius/assets/675753/55b6de45-19a4-4cf7-b181-50e1578ae59a)

## Příznak policy - public / private

V rámci vývojových schůzek se dohodlo, že se pro všechny instance přistupující do DNNT a ČDK **opustí příznak policy:public/private a je nahradí je lícencí**: 

 * [public](https://github.com/ceskaexpedice/kramerius/wiki/Licence-pro-d%C3%ADla-ve%C5%99ejn%C3%A1-dle-autorsk%C3%A9ho-z%C3%A1kona)
 * [onsite](https://github.com/ceskaexpedice/kramerius/wiki/Licence-pro-d%C3%ADla-dosutpn%C3%A1-pouze-v-prostor%C3%A1ch-knihovny)

Pro snadné překlopení příznaku na licence vznikl proces, který je popsán [zde](https://github.com/ceskaexpedice/kramerius/wiki/Proces-p%C5%99evodu-p%C5%99%C3%ADznaku-policy)


## Práva

Práva jsou definována obdobně jako v K5, jedná se o vazbu role akce dodatečné podmínky a licence.  Práva lze definovat na následující cestě:

**Správa oprávnění** &#8658; **Akce**

a pro přistup k dnnto dokumentům by situace mohla vypadat následovně: 

![image](https://github.com/ceskaexpedice/kramerius/assets/675753/e22ba7e1-cb38-4b36-8f84-28547bbfeb98)

Tedy uživatel s rolí **dnnt_user** bude schopen číst dokumenty, které budou mít licencí **dnnto**.  

## Logování

Logování pro NKP je dostupné na cestě: **Správa oprávnění** &#8658; **Statistiky** &#8658;  **Generování logů pro NK** &#8658;  **Generovat NKP logy**

![image](https://github.com/ceskaexpedice/kramerius/assets/675753/3e28722a-b3c6-45aa-8d75-595d500ce045)

Tlačítkem se spustí proces, který vygeneruje logy a připraví zip soubor dostupný přímo z administračního rozhraní. Na proces je možno rovněž navázat emailovou notifikaci. Pro tuto notifikaci je nutno definovat : 

- Musí být nakonigurované proměnné v souboru `mail.properties`:
   - Proměnné pro nastavení přístupu na smtp server.  Definice je popsána zde - https://docs.oracle.com/javaee/7/api/javax/mail/package-summary.html#package.description
- V souboru `configuration.properties` nasledující: 
```
nkp.logs.notification.from=emailová adresa odesílatele
nkp.logs.notification.recipients=emailové adresy příjmeců oddělené čárkami
nkp.logs.notification.subject=Předmět zprávy
nkp.logs.notification.text=Text mailu. Pro vložení nového řádku použijte escape sekvenci \n. P Pokud chcete vložit čárku, je třeba ji escapovat pomocí \, .
```        

Struktura logů odpovídá původnímu formátu definovanému [zde](https://github.com/ceskaexpedice/kramerius/wiki/DNNT-%E2%80%90-K5#logov%C3%A1n%C3%AD)

## Synchronizace s aplikací SDNNT

Synchronizase se seznamem je obdobná jako ve verzi K5. V aplikaci je dostupná na adrese **Repozitář** &#8658; **Hromadné úpravy** &#8658;  ** &#8658;  **Spustit proces kontroly SDNNT/Kramerius** 


![image](https://github.com/ceskaexpedice/kramerius/assets/675753/cab4f366-dda6-483a-a5e9-a3bc9d42fc7f)

Výsledekem je opět dialog rozdílů seznamu DNNT a konkrétní instance krameria a diloag je dostupný pod tlačítkem **Zobrazit výsledek procesu**

![image](https://github.com/ceskaexpedice/kramerius/assets/675753/240b2673-1bbb-4f06-82b6-0ef4453bdf03)

## eduid.cz/Keycloak

V digitální knihovně K7 je pro přihlašování implementován systém Keycloak, který je nezbytné začlenit do federace eduid.cz. Standardní distribuce Keycloaku tuto funkcionalitu nenabízí, a proto je používán upravený fork dostupný na adrese https://github.com/eosc-kc/keycloak. Plný popis instalace je vidět [zde](https://github.com/ceskaexpedice/kramerius/wiki/Keycloak-a-eduID).

 


 


