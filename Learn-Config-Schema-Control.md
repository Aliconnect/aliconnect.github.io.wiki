# Schema Control

<!-- DOCGEN START --><nav class='doctop'><a href='Learn-Config-Schema-ControlModule' class='prev'><span>←</span> <small>Learn Config Schema ControlModule</small></a><span> | </span><a href='Learn-Config-Schema-ControlIO' class='next'><small>Learn Config Schema ControlIO</small> <span>→</span></a></nav><!-- DOCGEN END -->


Toelichting

# Config

```yaml
components:
  schemas:
    Control:
      allOf:
      - EquipmentModule
      color: rgb(255,153,0)
      properties:
        Value:
          legend: Control
          title: Value
          idname: value

        SignalType:
          title: Type
          type: select
          options:
            Text:
              title: String
            D:
              title: Digital
              color: blue
            A:
              title: Analog
              color: yellow
            Bool:
              title: Boolean
            SByte:
              title: Signed Byte
            UBbyte:
              title: Unsigned Byte
            SInt:
              title: Signed Integer
            Uint:
              title: Unsigned Integer
            SDInt:
              title: Signed Double Integer
            UDInt:
              title: Unsigned Double Integer
            Float:
              title: Float
            Double:
              title: Double

            Date:
              title: Date
            Time:
              title: Time
            Datetime:
              title: Date and time
            Array:
              title: Array
            Object:
              title: Object
            '':
              title: Not applicable

        Permission:
          title: Permission
          type: radio
          options:
            rw: Read Write
            r: Read Only
            w: Write Only
        Direction:
          title: Direction (vervalt)
          type: radio
          options:
            I: Input
            O: Output

        Quality:
          title: Quality
          type: radio
          options:
            Valid:
              title: Valid
              color: green
            NotValid:
              title: NotValid
              color: orange
              CommunicationError:
                title: CommunicationError
                color: red
              UnInitialized:
                title: UnInitialized
                color: gray

        ReadAddress:
          legend: Modbus
          title: Read Address
          type: number
        # //ReadAddressLength:title: Read Address Length defaultvalue: 1 type: number
        ReadAddressBit:
          title: Bit number
          type: number

        OID:
          legend: SNMP
          title: OID
        SNMPType:
          title: SNMP Type
        # //RANGE
        MinValidValue:
          legend: Range
          title: Min Valid Value
          type: number
        MaxValidValue:
          title: Max Valid Value
          type: number
        Deadband:
          title: Deadband
          type: number
        MinRawValue:
          legend: Conversion
          title: Min Raw Value
          type: number
        MaxRawValue:
          title: Max Raw Value
          type: number
        MinEngValue:
          title: Min Engineering Value
          type: number
        MaxEngValue:
          title: Max Engineering Value
          type: number
```


<!-- DOCGEN START --><nav class='doctop'><a href='Learn-Config-Schema-ControlModule' class='prev'><span>←</span> <small>Learn Config Schema ControlModule</small></a><span> | </span><a href='Learn-Config-Schema-ControlIO' class='next'><small>Learn Config Schema ControlIO</small> <span>→</span></a></nav><!-- DOCGEN END -->

