# Kramerius pro VŠ - konfigurace krameria pro dobu korovavirové krize

[GIT repozitář se vzorovou konfiguraci](https://github.com/moravianlibrary/kramerius-vs)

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

1. Vygenerovat filtr na IdP https://ds.eduid.cz/filter.php a obsah nakopírovat do /var/www/kramerius.host/wayf-filter.txt
2. Vygenerovat soubor pro autorizaci podle IdP:

```
scripts/auth_idp.rules.php /var/www/kramerius.host/wayf-filter.txt > /etc/httpd/conf.d/auth_idp.rules
```
3. Zeditovat ve /var/www/kramerius.host/ soubory nedostatecne-opravneni a podminky-zpristupneni.
4. Poslat metadata z https://kramerius.host/Shibboleth.sso/Metadata do federace eduid.cz.
