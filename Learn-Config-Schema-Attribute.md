# Schema Attribute

<!-- DOCGEN START --><nav class='doctop'><a href='Learn-Config-Schema-Device' class='prev'><span>←</span> <small>Learn Config Schema Device</small></a></nav><!-- DOCGEN END -->


Toelichting

# Coonfig

```yaml
components:
  schemas:
    Attribute:
      allOf:
        - Item
      header:
        - [Tag,Title]
        - [Tagname, Name]
        - [AttributeType]
      properties:

        # Name:
        #   legend: Attribute
        #   title: Name
        # Title:
        #   title: title
        Description:
          title: Description

        # State:
        #   title: State
        #   idname: state
        StateMessage:
          title: StateMessage
        # VALUES
        # Value:title: Value idname: value type: meter attr:min: 200 max: 350 optimum: 230 low: 220 high: 280 unit: °C
        Value:
          title: Value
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
        AttributeType:
          legend: Type
          title: Attribute type
          type: select
          options: &AttributeTypeOption
            CriticalFailure:
              title: Critical Failure
              color: red
            NonCriticalFailure:
              title: Non Critical Failure
              color: orange
            Locking:
              title: Locking
              color: yellow
            Maintenance:
              title: Maintenance
            Running:
              title: Running
              color: green
            RunningMode:
              title: Running mode
            Security:
              title: Security
            PreWarning_1:
              title: Pre warning 1
            PreWarning_2:
              title: Pre warning 2
            PreWarning_3:
              title: Pre warning 3
            PreWarning_4:
              title: Pre warning 4
            PreWarning_5:
              title: Pre warning 5
            PreWarning_6:
              title: Pre warning 6
            PreWarning_7:
              title: Pre warning 7
            Measurement_1:
              title: Measurement 1
            Measurement_2:
              title: Measurement 2
            Measurement_3:
              title: Measurement 3
            Measurement_4:
              title: Measurement 4
            Measurement_5:
              title: Measurement 5
            Measurement_6:
              title: Measurement 6
            MeasurementErrorFlag:
              title: MeasurementErrorFlag
            NotApplicable:
              title: Not Applicable
        ValueType:
          title: Value type
          type: select
          options:
            text:
              title: String
            integer:
              title: Integer
            double:
              title: Double
            bool:
              title: Boolean
            date:
              title: Date
            time:
              title: Time
            datetime:
              title: Date and time
        # Enum:title: Options type: text options:0:title: 0=Not Active|!1=Active  1:title: 0=Active|1=Not Active
        Enum:
          title: Enummeration
          type: text
        Unit:
          title: Unit
          type: text
        Calc:
          title: Calculation function
          type: select
          options:
            OnlineHours:
              title: OnlineHours()
        # //DisplayMin:legend: Display title: Min type: number
        # //DisplayLow:title: Low type: number
        # //DisplayOptimum:title: Optimum type: number
        # //DisplayHigh:title: High type: number
        # //DisplayMax:title: Max type: number
        Min:
          legend: Display
          title: Min
          type: number
        Max:
          title: Max
          type: number
        Step:
          title: Step
          type: number
        Optimum:
          title: Optimum
          type: number
        Low:
          title: Low
          type: number
        High:
          title: High
          type: number
        Hysteresis:
          title: Hysteresis
          type: number
          step: 0.1
        # Master:
        #   title: Onderdeel van
        #   legend: Configuratie
        #   type: array
        # Src:
        #   title: Kopie van
        #   legend: Configuratie
        #   schema: '*'
        # //AlarmMax:legend: Alarm title: Low Alarm Margin type: number step: 0.1
        # //AlarmMin:title: Low Alarm Margin type: number step: 0.1
        # //AlarmLow:legend: Alarm title: Low Alarm Margin type: number step: 0.1
        # //AlarmLowAttributeType:title: Attribute type type: select options: AttributeTypeOption
        # //AlarmLowCount:title: Low Alarm Count type: number
        # //AlarmLowWarning:title: Low Warning Margin type: number step: 0.1
        # //AlarmLowWarningAttributeType:title: Attribute type type: select options: AttributeTypeOption
        # //AlarmLowWarningCount:title: Low Warning Count type: number
        # //AlarmHighWarning:title: High Warning Margin type: number step: 0.1
        # //AlarmHighWarningAttributeType:title: Attribute type type: select options: AttributeTypeOption
        # //AlarmHighWarningCount:title: High Warning Count type: number
        # //AlarmHigh:title: High Alarm Margin type: number step: 0.1
        # //AlarmHighAttributeType:title: Attribute type type: select options: AttributeTypeOption
        # //AlarmHighCount:title: High Alarm Count type: number
        # //AlarmHysteresis:title: Hysteresis type: number step: 0.1
```


<!-- DOCGEN START --><nav class='doctop'><a href='Learn-Config-Schema-Device' class='prev'><span>←</span> <small>Learn Config Schema Device</small></a></nav><!-- DOCGEN END -->

