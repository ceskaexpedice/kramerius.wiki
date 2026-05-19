# Token model (Keycloak OIDC) v Kramerius

## Přehled

Kramerius používá OIDC Bearer tokeny z Keycloak.

---

## OIDC část

- exp
- iat
- iss
- sub
- aud
- azp
- session_state
- sid

---

## realm_access

```json
{
  "roles": []
}
```
## resource_access

```json
{
  "account": {
    "roles": []
  }
}
```

Identity atributy
email
preferred_username
displayName
eduPerson*
Role vs atributy
realm_access.roles = autorizace vstup
resource_access.roles = technické role
attributes = identita

Kramerius Security Context

Token je transformován do interního modelu.

Shrnutí

Token je vstupní struktura pro Kramerius security.