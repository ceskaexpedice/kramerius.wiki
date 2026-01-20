# Reference

Tato sekce obsahuje **kompletní technickou referenční dokumentaci** systému Kramerius.

Reference odpovídají především na otázku:  
**„Jak přesně je to definováno?“**

Slouží jako **zdroj pravdy** pro:
- rozhraní
- konfiguraci
- formáty dat
- bezpečnostní detaily

---

## Co v Reference najdete

Reference obsahuje **úplné a přesné informace**, bez ohledu na jejich složitost.

Typicky zde najdete:
- popis **REST API** (endpointy, parametry, odpovědi)
- konfigurační klíče a jejich význam
- bezpečnostní detaily (tokeny, role, claimy)
- formáty dat a struktur
- technické limity a chování systému

Reference je psaná tak, aby:
- byla přesná
- byla jednoznačná
- byla dlouhodobě stabilní

---

## Co Reference záměrně neobsahuje

Reference:
- nevysvětluje **proč** věci fungují (to je v *Core Concepts*)
- neukazuje **jak postupovat krok za krokem** (to je v *Guides*)
- nepopisuje ucelené reálné příběhy (to je v *Scenarios*)

Pokud hledáte:
- **postup** → *Guides*
- **vysvětlení pojmů** → *Core Concepts*
- **ucelený scénář napříč systémem** → *Scenarios*

---

## Pro koho je Reference určena

Reference je určena především pro:
- **administrátory**, kteří potřebují přesnou konfiguraci
- **vývojáře**, kteří pracují s API a integracemi
- **pokročilé uživatele**, kteří řeší specifické nebo nestandardní situace

Pro první seznámení se systémem není Reference vhodný vstupní bod.

---

## Struktura Reference

Reference je členěna podle **technických oblastí systému**, nikoli podle rolí.

### 🔌 REST API
- kompletní popis endpointů
- parametry, návratové hodnoty
- chybové stavy
- příklady volání

👉 viz **Reference – REST API**

---

### ⚙️ Konfigurace
- konfigurační soubory a proměnné
- význam jednotlivých nastavení
- výchozí hodnoty
- dopady změn konfigurace

👉 viz **Reference – Configuration**

---

### 🔐 Security
- autentizace a autorizace
- struktura tokenů
- role, oprávnění a claimy
- integrace s externím IdP

👉 viz **Reference – Security**

---

### 📦 Datové modely a formáty
- struktura digitálních objektů
- metadata
- interní a integrační formáty
- vazby mezi objekty

👉 viz **Reference – Data Model**

---

### ⚡ Limity a chování systému
- výkonnostní charakteristiky
- známá omezení
- typické chybové stavy
- očekávané chování v hraničních situacích

👉 viz **Reference – System Behavior**

---

## Jak Reference používat

Reference se typicky:
- **nečte celá**
- používá se jako **lookup dokumentace**
- otevírá se z Guides nebo Scenarios pomocí odkazů

Doporučený postup:
1. Začněte v *Guides* nebo *Scenarios*
2. V případě potřeby přejděte do *Reference*
3. Po vyřešení problému se vraťte zpět

---

## Vztah Reference k ostatním částem dokumentace

- **Getting Started**  
  → pomáhá zvolit správnou cestu

- **Core Concepts**  
  → vysvětluje pojmy a principy

- **Guides**  
  → ukazují praktické postupy

- **Reference**  
  → definuje přesné technické detaily

- **Scenarios**  
  → propojují více oblastí do ucelených řešení

---

Reference je záměrně:
- detailní
- technická
- méně „čtivá“

Jejím cílem není uživatele provést systémem, ale dát mu **přesnou odpověď ve chvíli, kdy ji potřebuje**.
