# Schema Contact

<!-- START --><nav class='doctop'><a href='Learn-Config-Schema-Folder' class='prev'><span>←</span> <small>Folder</small></a><span> | </span><a href='Learn-Config-Schema-Company' class='next'><small>Company</small> <span>→</span></a></nav><!-- END -->

Introductie

# Derived from Item

```yaml
components:
  schemas:
    Contact:
      allOf:
      - Item
```

# Basic properties

```yaml
components:
  schemas:
    Contact:
      properties:
        Initials:
          legend: Contactperson
          title: Initials
        GivenName:
          title: GivenName
        FirstName:
          title: FirstName
        MiddleName:
          title: MiddleName
        Surname:
          title: Surname
```

# Header

```yaml
components:
  schemas:
    Contact:
      header:
      - - GivenName
        - FirstName
        - MiddleName
        - Surname
      - - Department
      - - OfficeLocation
```

# State

```yaml
components:
  schemas:
    Contact:
      properties:
        State:
          type: radio
          filter: 1
          send: 1
          title: Functie Status
          hostID: 1
          options:
            offline:
              title: Offline
              color: rgb(130,130,130)
            online:
              title: Online
              color: rgb(50,50,200)
            focus:
              title: Focus
              color: rgb(50,50,200)
```

# Company properties

```yaml
components:
  schemas:
    Contact:
      properties:
        Company:
          legend: Company
          title: Company
          schema: Company
          idname: masterID
        CompanyName:
          title: CompanyName
        OfficeLocation:
          title: OfficeLocation
        Department:
          title: Afdeling
          filter: 1
          schema: Department
        Manager:
          title: Manager
          schema: Contact
        Assistant:
          title: Assistant
          hostID: 1
          schema: Contact
        JobTitle:
          legend: Job
          title: JobTitle
          filter: 1
        StartDateTime:
          title: StartDateTime
          type: date
        FinishDateTime:
          title: FinishDateTime
          type: date
        Arbeidsrelatie:
          title: Contract
          type: radio
          filter: 1
          options:
            werknemer:
              title: Werknemer
              color: rgb(112,48,160)
            interim:
              title: Interim
              color: rgb(112,48,160)
            detachering:
              title: Detachering
              color: rgb(0,176,240)
        BusinessPhones0:
          legend: Contactgegevens
          title: Company Phone
          type: tel
          hostID: 1
        BusinessHomePage:
          title: Company Website
          type: url
          hostID: 1
        EmailAddresses1Address:
          title: Company Email
          type: email
          hostID: 1
        MobilePhone1:
          title: Contact Mobile
          type: tel
        BusinessPhones1:
          title: Contact Phone
          type: tel
        EmailAddresses0Address:
          title: Contact Email
          type: email
          rights: 3
        BusinessAddress:
          title: BusinessAddress
          type: address
          location: true
        OtherAddress:
          title: Post adres
          type: address
        EmailAddresses2Address:
          legend: "Priv\xE9 contactgegevens"
          title: EmailAddresses2Address
          type: email
          state: personal
        HomePhones0:
          title: HomePhones0
          type: tel
        HomePhones1:
          title: HomePhones1
          type: tel
        SpouseName:
          title: SpouseName
        Birthday:
          title: Birthday
          type: date
        HomeAddress:
          title: HomeAddress
          type: address
        AfspraakDatum:
          legend: Planning
          title: Volgend overleg
          user: host
          type: date
        AfspraakTijd:
          title: Starttijd
          user: host
          type: time
        AfspraakOnderwerp:
          title: Onderwerp
          user: host
          type: textarea
        ResourceName:
          legend: Resource settings
          title: Resource name
          idname: keyname
        ResourceType:
          title: Resource type
        ResourceAvail:
          title: Beschikbaarheid
          unit: FTE
        ResourcePlan:
          title: Planbaar
          unit: FTE
        verlof:
          title: Verlof
          type: textarea
        Gebruiker:
          legend: Account
          title: User
          class: account
          idname: toID
        groupID:
          title: Usergroup
          type: text
          class: groups
        Product:
          title: Products
          type: array
          schema: System
        Children:
          type: array
```
ArrayArrayArrayArrayArrayArray

<!-- START --><nav class='doctop'><a href='Learn-Config-Schema-Folder' class='prev'><span>←</span> <small>Folder</small></a><span> | </span><a href='Learn-Config-Schema-Company' class='next'><small>Company</small> <span>→</span></a></nav><!-- END -->

