# Díla nedostupná na trhu 

Článek popisuje zmněny v systému Kramerius, které byly provedeny pro potřeby poskytování děl nedostupných na trhu, zkráceně DNNT. 

## Práva

Byly přidány tři nová pravidla. Dvě určené pro přístup pro čtení  a jeden pro zabezpečení přístupu k PDF a tisku (Tisk a PDF musí být pro díla poskytnutá v rámci DDNT zakázaný). Očekávané scénáře mohou být následující: 

1) Zabezpečení pro autentizované uživatele. Nastavení práv by v tomto případě mohlo vypadat následovně: 

 * Pro čtení 
![Globální akce READ](dnnt_images/GlobalActions-read.PNG)
![Nastavenení pro čtení](dnnt_images/read_ip_filter.PNG)

 * Pro zakázání generování PDF a tisku 
![Globální akce PDF](dnnt_images/GlobalActions-pdf.PNG)
![Nastavenení pro přístup na PDF and Print endpoint](dnnt_images/pdf_dnnt.PNG)
 

2) Zabezpečení pro uživatele přistupující z konkrétních IP adres. Nastavení práv by mohlo následovně: 
 
 * Pro čtení 
![Globální akce READ](dnnt_images/GlobalActions-read.PNG)
![Nastavenení pro čtení](dnnt_images/read_auth_users.PNG)

 * Zabezpečení pro PDF je stejné jako v předchozím případě


Poznámka: V případě, že je nastaven příznak pro čtení a není k němu přidáno pravidlo zakazující přístup k PDF, objevuje se v logu výjimka.  

## Logování

Přístupy ke konkrétním titulům jsou logovány do souboru samostatným loggerem a poté zpracovávány.  Logger má vyhrazené jméno `dnnt.access` a předpokládá se, že hlášky z tohoto loggeru boudou konfiguračně odděleny do samostatného souboru.     Konfigurace pro logování je možno najít zde. 

Oproti předchozímu návrhu je rozšířený počet logovaných informací.  Nyní se pro každý přístup na objekt loguje následující: 

 - **PID** - pid objektu který byl dotazován.  Může se jednat o obrázek případně o deskriptor obrázku pro zoomify prohlížečku. 
 - **remoteAddr** - Adresa ze které se byl poslán request
 - **username, email** - Pokud je přihlášený uživatel, vypisuje přihlašovací jméno a email. 
 - **rootTitle** - Titulek kořenového titulu.  
 - **dcTitle** - Titulek dotazované stránky.  
 - **date** - Datum přístupu.  
 - **rootPid**- PID hlavního dokumentu.   
 - **rootModel** - Model hlavního dokumentu.   


Jeden z možných scénářů jak zpracovávat a zobrazit výsledky je pomocí nástrojů ELK stacku. Pro demonstrační účely byl vytvořen konfigurační soubor logstash, který je ke stažení zde.  

_**Poznámka: Očekává se, že se rozsah logovaných informací může ještě změnit s ohledem na budoucí požadavky. **_ 


## Příznak dnnt a způsob uložení ve fedoře a v indexu 

Ve fedoře je příznak dnnt je ukládán v RELS-EXT kořenového titulu následujícím způsobem. 
```xml
<dnnt xmlns="http://www.nsdl.org/ontologies/relationships#">true</dnnt>
```
Do indexu se během reindexace propaguje do všech podúrovní až na úroveň stránek.  

## API 

Klientské api se rozšířilo o možnost získat informace o tom, zda požadovaný objekt má příznak dnnt a zda je stránka je přistup na stránku možný právě z tohoto důvodu.  Výstup z API může vypadat následovně: 

```json
{
	"dnnt": true,
	"providedByDnnt": true,

	"datanode": false,
	"context": [
		[{
			"pid": "uuid:5035a48a-5e2e-486c-8127-2fa650842e46",
			"model": "monograph"
		}]
	],
	"pid": "uuid:5035a48a-5e2e-486c-8127-2fa650842e46",
	"model": "monograph"
        ....
}
```

## Proces pro označování děl  do režimu DNNT 







