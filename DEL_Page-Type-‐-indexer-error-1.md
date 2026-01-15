## Typ strany

Chyba ve streamu BIBLIO_MODS. Očekává se typ strany.

```diff
<mods:modsCollection xmlns:mods="http://www.loc.gov/mods/v3">
   <mods:mods xmlns:foxml="info:fedora/fedora-system:def/foxml#" xmlns:xlink="http://www.w3.org/1999/xlink" version="3.6">
    <mods:identifier type="uuid">34ebc079-5251-47df-9dd5-f1ebaebfe758</mods:identifier>
-       <mods:part>
+       <mods:part type="expected_page_type">
```