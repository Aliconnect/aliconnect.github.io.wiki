# Configuratie

# Contact

# basis contact

```yaml
components:
  schemas:
    Contact:
      color: green
      security: *basic_security
      header:
      - [GivenName,FirstName,MiddleName,Surname]
      properties:
        Initials:
          label: Contactpersoon
          title: Initialen
        GivenName:
          title: Roepnaam
        FirstName:
          title: Voornamen volluit
        MiddleName:
          title: Tussenvoegsel
        Surname:
          title: Achternaam
```

## lux contact

wer gaan nu een company toegeogen aan het contact

```yaml
components:
  schemas:
    Contact:
      color: green
      security: *basic_security
      header:
      - [GivenName,FirstName,MiddleName,Surname]
      properties:
        Initials:
          label: Contactpersoon
          title: Initialen
        GivenName:
          title: Roepnaam
        FirstName:
          title: Voornamen volluit
        MiddleName:
          title: Tussenvoegsel
        Surname:
          title: Achternaam
        Company:
          label: Organisatie
          title: Organisatie
          classID: 1002
          idname: masterID
        CompanyName:
          title: Organisatie naam
```
