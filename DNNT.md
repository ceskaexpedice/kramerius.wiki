# Díla nedostupná na trhu 

Článek popisuje zmněny v systému Kramerius které byly provedeny pro potřeby poskytování děl nedostupných na trhu, zkráceně DNNT. 

## Práva

Byly přidány tři nová pravidla. Dvě určené pro přístup pro čtení  a jeden pro zabezpečení přístupu k PDF a tisku. Očekávané (a podporované) scénáře potom mohou být: 

1) Zabezpečení pro autentizované uživatele. Nastavení práv by v tomto případě mohlo vypadat následovně: 

 * Pro čtení 
![Globální akce READ](dnnt_images/GlobalActions-read.PNG)
![Nastavenení pro čtení](dnnt_images/read_auth_users.PNG)

 * Pro zakázání generování PDF a tisku 
![Globální akce PDF](dnnt_images/GlobalActions-pdf.PNG)
![Nastavenení pro přístup na PDF and Print endpoint](dnnt_images/pdf_dnnt.PNG)
 

2) Zabezpečení pro uživatele přistupující z konkrétních IP adres. Nastavení práv by mohlo následovně: 
 
 * Pro čtení 
![Globální akce READ](dnnt_images/GlobalActions-read.PNG)
![Nastavenení pro čtení](dnnt_images/read_auth_users.PNG)

 * Zabezpečení pro PDF je stejné jako v předchozím případě


## Logování

Přístupy ke konkrétním titulům jsou logovány do souboru samostatným loggerem. Předpokládá se, že budou poté zpracovány samostatně. 


## Příznak dnnt 

## Proces pro zpracování  







