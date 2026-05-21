# Storage concepts

Tato kapitola popisuje základní koncepty ukládání dat v systému **Kramerius**. Nejedná se o instalační ani konfigurační návod, ale o vysvětlení *co jednotlivé komponenty jsou* a *proč existují*.

## Přehled

Kramerius pracuje s několika typy úložišť:

* **Objektové úložiště digitálních objektů** (Akubra / LegacyFS)
* **Indexy v Solr** (vyhledávací, processing, logy)
* **Databázové úložiště** (metadata, stavové informace)

Každý z těchto prvků má odlišnou roli a životní cyklus.

---

## Akubra repository

**Akubra** je moderní úložiště digitálních objektů používané v Kramerius 7. Slouží k ukládání binárních dat (obrazy, PDF, ALTO, OCR výstupy atd.).

Základní vlastnosti:

* ukládání objektů do filesystemu
* možnost rozdělení objektů do adresářové struktury pomocí *patternu*
* nezávislost na konkrétní aplikační instanci

Akubra nahrazuje starší přístup **LegacyFS**, který byl používán v Kramerius 5.

---

## LegacyFS

**LegacyFS** představuje původní způsob ukládání dat v Kramerius 5. Struktura adresářů i způsob adresace objektů je odlišný od Akubra.

LegacyFS je v Kramerius 7 podporován především z důvodu:

* migrace starších instalací
* zachování kompatibility se stávajícími daty

V nových instalacích je doporučeno používat Akubra.

---

## Pattern ukládání objektů

Pattern určuje, jakým způsobem jsou objekty fyzicky rozloženy do adresářů na filesystemu.

Cílem patternu je:

* zabránit velkému počtu souborů v jednom adresáři
* zlepšit výkon filesystemu
* umožnit škálování úložiště

Konkrétní syntaxe patternu a její konfigurace je popsána v části **References**.

---

## Solr indexy

Kramerius používá více Solr jader, z nichž každé má specifickou roli:

* **Search index** – index pro koncové vyhledávání
* **Processing index** – index používaný při zpracování dat (importy, generování derivátů)
* **Logs index** – provozní a aplikační logy

Oddělení indexů umožňuje:

* lepší výkon
* nezávislé rebuildy
* jednodušší správu

---

## Vazba mezi úložišti

Digitální objekt v Kramerius je reprezentován:

* binárními daty v Akubra / LegacyFS
* popisnými metadaty v databázi
* indexovanými daty v Solr

Tyto části dohromady tvoří jeden logický celek, přestože jsou fyzicky uloženy odděleně.
