# Config Schema Enterprise

<!-- START --><nav class='doctop'><a href='Learn-Config-Schema-Company' class='prev'><span>←</span> <small>Company</small></a><span> | </span><a href='Learn-Config-Schema-Site' class='next'><small>Site</small> <span>→</span></a></nav><!-- END -->

Toelichting

# Configuration

```yaml
components:
  schemas:
    Enterprise:
      allOf:
      - Item
      color: rgb(255,167,167)
      header:
      - - Prefix
        - Tag
        - CompanyName
        - OfficeLocation
      - - Description
      - - BodyHTML
      properties:
        CompanyName:
          legend: Organisatie
          title: Organisation
          default: Test
        OfficeLocation:
          title: Site
        Department:
          title: Department
        BusinessPhones0:
          title: Telefoon
          type: tel
        BusinessHomePage:
          title: Website
          type: url
        EmailAddresses1Address:
          title: Business Email
          type: email
        CompanyDescription:
          title: Company Description
          type: textarea
        Activiteiten:
          title: Company Activity
          type: textarea
        CompanyFax:
          title: Company Fax
          type: tel
          hostID: 0
        CompanyEmail:
          title: Company Email
          type: emailaddress
          address:
            type: email
          Name: []
          hostID: 0
        CompanyEmailSales:
          title: Company Email Verkoop
          type: email
        CompanyEmailPurchase:
          title: Company Email Inkoop
          type: email
        CompanyEmailService:
          title: Company Email Service
          type: email
        CompanyEmailInvoice:
          title: Company Email Facturen
          type: email
        BusinessAddress:
          legend: Address
          type: object
          format: address
          location: geolocatie
        BusinessAddressStreet:
          format: hidden
          filter: 1
        BusinessAddressNumber:
          format: hidden
          type: number
        BusinessAddressAdd:
          format: hidden
          type: string
        BusinessAddressPostalCode:
          format: hidden
          filter: 1
        BusinessAddressCity:
          format: hidden
          filter: 1
        BusinessAddressTown:
          format: hidden
          filter: 1
        BusinessAddressState:
          format: hidden
          filter: 1
        BusinessAddressCountry:
          format: hidden
          filter: 1
```

<!-- START --><nav class='doctop'><a href='Learn-Config-Schema-Company' class='prev'><span>←</span> <small>Company</small></a><span> | </span><a href='Learn-Config-Schema-Site' class='next'><small>Site</small> <span>→</span></a></nav><!-- END -->

