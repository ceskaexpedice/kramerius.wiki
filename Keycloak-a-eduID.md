K rozjetí eduID federace je potřeba použít [fork Keycloaku](https://github.com/eosc-kc/keycloak) verze 18 vyvíjeným EOSC.

Jak rozjet:
1. Nainstalovat nejnovější [release](https://github.com/eosc-kc/keycloak/releases) (nejlépe od verze [18.0.1-2.17) s [přihlašovacím motivem vytvořeným MZK](https://github.com/moravianlibrary/keycloak-kramerius-theme) ve větvi (branch) kramerius
2. Rozjet Keycloak příkazem `/opt/keycloak/bin/kc.sh --verbose start`. Další přidatné konfigurace Keycloaku jsou popsány [zde](https://www.keycloak.org/server/configuration). Keycloak běží na výchozím portu 8080.

Jak nakonfigurovat s eduID:
1. Udělat potřebné kroky 3 a 4 dle návodu popsány na této [stránce](https://github.com/ceskaexpedice/kramerius/wiki/Keycloak).
2. Přidat v realmu `kramerius` `cs` a `en` locale v `Realm settings` -> `Themes` -> `Supported Locales`
3. Povolit v realmu `kramerius` duplikátní maily uživatelů `Realm settings` -> `Login` -> `Duplicate emails`
4. V Keycloak konzoli v realmu `kramerius` přidat novou federaci v modulu `SAML federation` -> `Add federation` -> `SAML v2.0 federation`

| SAML federation   ||
|---|---|
| Alias | eduid |
| Import from (ČDK filtr) | 	https://raw.githubusercontent.com/moravianlibrary/cdk-idp-list/main/idp.xml |
| Update frequency | 720 (6 hours) |
| Category | Identity providers |

### Identity Providers federation config

| Name | Option
|---|---|
| Sync Mode | force
| NameID Policy Format | Transient 

#### Principals

| Principal Type | Attribute 
|---|---|
| Attribute \[Name\] | urn:oid:1.3.6.1.4.1.5923.1.1.1.13 |

nebo přes POST na API endpoint `/admin/realms/kramerius/saml-federations/instances` s JSONem
```
{
        'providerId': 'saml',
        'entityIdDenyList': [],
        'entityIdAllowList': [],
        'registrationAuthorityDenyList': [],
        'registrationAuthorityAllowList': [],
        'categoryAllowList': {},
        'category': 'Identity Providers',
        'categoryDenyList': {},
        'config': {
            'nameIDPolicyFormat': 'urn:oasis:names:tc:SAML:2.0:nameid-format:transient',
            'principalType': 'SUBJECT',
            'postBindingResponse': 'true',
            'xsltOverride': '',
            'wantAssertionsEncrypted': 'optional',
            'spEntityId': kc_url + '/realms/kramerius',
            'postBindingLogoutReceivingRequest': '',
            'wantAuthnRequestsSigned': '',
            'wantLogoutRequestsSigned': '',
            'wantAssertionsSigned': '',
            'signSpMetadata': '',
            'attributeConsumingServiceIndex': '',
            'syncMode': 'FORCE',
            'multiplePrincipals': '[{"principalType":"ATTRIBUTE","principalAttribute":"urn:oid:1.3.6.1.4.1.5923.1.1.1.13"}]',
        },
        'url': 'https://raw.githubusercontent.com/moravianlibrary/cdk-idp-list/main/idp.xml',
        'alias': 'eduid',
        'updateFrequencyInMins': 720,
    }
```
5. Přidat potřebné mappery atributů ve federaci `SAML federation` -> `eduid` -> `mappers`
6. Vygenerovat validní SAML metadata [skriptem](https://github.com/moravianlibrary/keycloak-metadata-helper) a přidat metadata do vaší entity v [MetaMan](https://metaman.eduid.cz/)

## DNNT
Seznam institucí zapojených do DNNT je k nalezení v repozitáří [NLCR/KramVS](https://github.com/NLCR/KramVS).

Obsahuje:
- Metadata ID NDK 
- Seznam institucí zapojených do DNNT přes eduID



