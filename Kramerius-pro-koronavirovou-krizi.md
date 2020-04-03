# Kramerius pro VŠ - konfigurace krameria pro dobu korovavirové krize

[GIT repozitář se vzorovou konfiguraci](https://github.com/moravianlibrary/kramerius-vs)

Placeholder kramerius.host v konfiguračních souborech a názvech adresářů přijde nahradit za jméno serveru, na kterým poběží kramerius pro VŠ.

## Konfigurace a instalace shibbolethu

Do /etc/yum.repos.d/shibboleth.repo dát:

```
[shibboleth]
name=Shibboleth (CentOS_7)
# Please report any problems to https://issues.shibboleth.net
type=rpm-md
mirrorlist=https://shibboleth.net/cgi-bin/mirrorlist.cgi/CentOS_7
gpgcheck=1
gpgkey=https://download.opensuse.org/repositories/security:/shibboleth/CentOS_7/repodata/repomd.xml.key
enabled=1
```

A spustit:

```
yum install shibboleth.x86_64 -y
```

Upravit konfiguraci shibbolethu v adresáři /etc/shibboleth/ podle vzoru:

* shibboleth2.xml
* metadata-template.xml

Do souboru attribute-map.xml přidat:

```xml
    <Attribute name="urn:oid:1.3.6.1.4.1.34998.3.3.1.11" id="voPersonExternalAffiliation"/>
    <Attribute name="urn:oid:1.3.6.1.4.1.5923.1.1.1.13" id="eduPersonUniqueId"/>
```

## Konfigurace a instalace Apache

Nainstalovat apache web server a smazat úvodní stránku:

```
yum install httpd.x86_64
rm /etc/httpd/conf.d/welcome.conf
```

Povolit poslouchání na portu 81 v /etc/httpd/conf/httpd.conf:

```
Listen 127.0.0.1.81
```

Nakonfigurovat Apache podle vzoru:

1. Nastavení adresy Krameria se provádí v etc/httpd/conf.d/000-kramerius.host.conf v:
```
RewriteCond %{ENV:authorized_by_attr} =true
RewriteCond %{ENV:authorized_by_idp} =true
RewriteRule ^/search/(.*) http://localhost:8080/search/$1 [P,L]
```
2. V případě zoomify klienta povolit přístup na dlaždice imageserveru - zakomentovat či odstranit tento řádek:
```
RewriteCond %{QUERY_STRING} !stream=IMG_THUMB
RewriteRule /search/img - [R=403,NC,L]
```

3. Vygenerovat filtr na IdP https://ds.eduid.cz/filter.php a obsah nakopírovat do /var/www/kramerius.host/wayf-filter.txt
4. Vygenerovat soubor pro autorizaci podle IdP:
```
scripts/auth_idp.rules.php /var/www/kramerius.host/wayf-filter.txt > /etc/httpd/conf.d/auth_idp.rules
```
5. Zeditovat ve /var/www/kramerius.host/ soubory nedostatecne-opravneni a podminky-zpristupneni.
6. Poslat metadata z https://kramerius.host/Shibboleth.sso/Metadata do federace eduid.cz.
