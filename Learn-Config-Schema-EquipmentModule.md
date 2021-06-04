# Schema EquipmentModule

<!-- DOCGEN START -->
<nav class='doctop'>
<a class='up' href='Learn-Config-Schema-Engineering' title='Learn Config Schema Engineering'></a>
<a class='prev' href='Learn-Config-Schema-Unit' title='Learn Config Schema Unit'></a>
<a class='next' href='Learn-Config-Schema-ControlModule' title='Learn Config Schema ControlModule'></a>
</nav>
<!-- DOCGEN END -->

Toelichting

# Configuration

```yaml
components:
  schemas:
    EquipmentModule:
      allOf:
      - Item
      color: rgb(255,192,0)
      header:
      - - Prefix
        - Tag
        - Title
        - Brand
        - Product
        - Model
        - Type
        - Serie
      - - Tagname
        - Version
        - Shape
        - Material
      - - IPAddress
        - Port
      properties:
        Model:
          legend: Product
          title: Model
          filter: 1
        Type:
          title: Type
          filter: 1
        Serie:
          title: Serie
          filter: 1
        Version:
          title: Version
          filter: 1
        Shape:
          title: Vorm
          filter: 1
        Material:
          title: Material
          filter: 1
        Brand:
          filter: 1
        Subject:
          title: Subject
        Summary:
          title: Summary
        Product:
          title: Product(vervalt)
        IPAddress:
          legend: Network
          title: IP address
        Port:
          title: Port
        PollInterval:
          title: Poll Interval
          type: number
          unit: ms
        ReadAddress:
          legend: Modbus
          title: Read Address
        ReadLength:
          title: Read Length
        Community:
          legend: SNMP
          title: Community
```
