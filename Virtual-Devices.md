## Virtual Devices

### Introduction
Virtual devices are a possibility to "create" a kind of proxy device in Free@Home for devices outside to Free@Home, but in Home-Assistant. Below is a description of each currently supported device including how to create it and possible use cases.

### Preparation
Enable **Include virtual devices?** in the integration options; it is disabled by default.

#### Creating a virtual device in Home Assistant

> **Availability:** The guided action is included in integration version
> [1.17.0b1](https://github.com/kingsleyadam/local-abbfreeathome-hass/releases/tag/1.17.0b1)
> and later. On older versions, use the [Swagger interface](#creating-a-virtual-device-with-swagger).

Run the **ABB-free@home: Virtual device** action, for example from
**Developer tools > Actions**, or from a script or automation.

| Field | Description |
| --- | --- |
| System Access Point | The integration entry to use. Only required when more than one SysAP is configured. |
| Device type | Pick a type from the dropdown (default: **Switch**), or enter a custom API type. |
| Device name | Name shown in Free@Home. Set it when creating; leave it empty when updating to keep the current name. |
| Virtual device ID | A unique ID of 1-64 letters, numbers, underscores or hyphens, for example `ha-virtual-switch-01`. This is the original `nativeId`, not the generated `6000...` serial. **Remember it: reuse the same ID to update the device later.** |
| Lifetime | Seconds before the device becomes unresponsive without another call (default: **Unlimited**, `-1`). Timed lifetimes must be 180-86400 seconds and need regular keepalive calls. `0` only marks the device offline; delete it manually in the Free@Home app. |
| Advanced energy meter settings | Energy meter only: flavor and capability IDs. Defaults are filled in automatically; see [EnergyMeterv2](#energymeterv2). |

Dropdown device types:

| Dropdown label | API type |
| --- | --- |
| Switch | `SwitchingActuator` |
| Dimmer | `DimActuator` |
| Window/door sensor | `WindowSensor` |
| Room thermostat | `RTC` |
| Weather station | `WeatherStation` |
| Brightness sensor | `Weather-BrightnessSensor` |
| Rain sensor | `Weather-RainSensor` |
| Temperature sensor | `Weather-TemperatureSensor` |
| Wind sensor | `Weather-WindSensor` |
| Temperature sensor (air quality) | `AirQualityTemperature` |
| Energy meter | `EnergyMeterv2` |

The same action in YAML:

```yaml
action: abbfreeathome_ci.virtual_device
data:
  type: SwitchingActuator
  displayname: Virtual switch
  serial: ha-virtual-switch-01
  ttl: "-1"
```

The action only creates the device in Free@Home. Linking it to a real Home
Assistant entity requires automations, as described for each device below.

#### Creating a virtual device with Swagger
On integration versions before 1.17.0b1, or for advanced use, the built-in
Swagger interface `http://<ip-of-sysap>/swagger/fhapi` can be used. Click
`Authorize` in the upper right, enter the API user and password, and use the
`virtualdevice` endpoint with a unique `serial` and a JSON body such as:

```json
{
  "type": "SwitchingActuator",
  "properties": {
    "ttl": "-1",
    "displayname": "<Name you want to have the virtual device shown>"
  }
}
```

Use the API type from the table above. For `EnergyMeterv2`, also add
`"flavor": "E"` and `"capabilities": [16, 17, 18, 19, 22, 28]` to `properties`.

#### After creation
Place the virtual device on your Free@Home floorplan. From 1.17.0b1, it then
appears in Home Assistant automatically; on older versions, reload the
integration. Alternatively, enable **Include channels NOT on the free@home
floorplan?** if the device will not be placed on the floorplan.

#### WindowDoorSensor
**Creation:**
Choose **Window/door sensor** (`WindowSensor`) as the device type.

**Use Case:**
You have a non-F@H door-sensor (e.g. Aqara) in Home-Assistant and want to see/react on the status of this sensor in F@H.

**HA-Implementation:**
A virtual door-sensor will be shown in HA as a switch. Create an automation, which reacts on the state-changes of the real sensor and update the virtual door-sensor accordingly.

#### WeatherStation
**Creation:**
Choose **Weather station** (`WeatherStation`) as the device type.

**Use Case:**
You have a non-F@H weather-station (e.g. HomematicIP) in Home-Assistant and want to see/react on the status of this sensor in F@H.

**HA-Implementation:**
A virtual weather-station shows up in HA with several entities (see below). Create an automation, which reacts on the state-changes of the real sensors and update the corresponding entities of the virtual weather-station.
| HA-Entity        | Type   | Comments                                                  |
| ---------------- | ------ | --------------------------------------------------------- |
| Brightness Level | Number | brightness in lx, min-value = 0, float                    |
| Brightness Alarm | Switch |                                                           |
| Temperature      | Number | float                                                     |
| Frost Alarm      | Switch |                                                           |
| Wind Speed       | Number | speed in m/s, min-value = 0, float                        |
| Wind Force       | Number | force in beaufort, min-value = 0, max-value = 12, integer |
| Wind Alarm       | Switch |                                                           |
| Rain Alarm       | Switch |                                                           |

#### EnergyMeterv2
**Creation:**
Choose **Energy meter** (`EnergyMeterv2`) as the device type. The flavor (`E`) and capability IDs (`[16, 17, 18, 19, 22, 28]`, creating meter, battery and inverter channels) are filled in automatically, including on updates. To keep custom values, set them under **Advanced energy meter settings**.

**Use Case:**
You have all your energy-stuff (Two Way Meter, Inverter, Battery) in Home-Assitant and want to see the status of that in F@H.

**HA-Implementation:**
A virtual energy-meter shows up in HA with several entities (see below). Create an automation, which reacts on the state-changes of the real sensors and update the corresponding entities of the virtual energy-meter.
| HA-Entity                            | Type   | Comments                                                                      |
| ------------------------------------ | ------ | ----------------------------------------------------------------------------- |
| Battery Power                        | Number | power going in and out of the battery now in Kilowatt, float                  |
| Battery SOC                          | Number | SOC of the battery, min-value = 0, max-value = 100, integer                   |
| Battery Imported Energy Today        | Number | energy going in the battery today in Watt Hours, min-value = 0, integer       |
| Battery Exported Energy Today        | Number | energy going out of the battery today in Watt Hours, min-value = 0, integer   |
| Battery Imported Energy Total        | Number | energy going in the battery totally in Watt Hours, min-value = 0, integer     |
| Battery Exported Energy Total        | Number | energy going out of the battery totally in Watt Hours, min-value = 0, integer |
| Inverter Current Power               | Number | power produced by the inverter now in Watt, float                             |
| Inverter Imported Energy Today       | Number | energy produced by the inverter today in Watt Hours, min-value = 0, integer   |
| Inverter Imported Energy Total       | Number | energy produced by the inverter totally in Watt Hours, min-value = 0, integer |
| Two Way Meter Current Power Consumed | Number | power going in and out of the household now in Watt, float                    |
| Two Way Meter Imported Energy Today  | Number | energy imported from the grid today in Watt Hours, min-value = 0, integer     |
| Two Way Meter Exported Energy Today  | Number | energy exported to the grid today in Watt Hours, min-value = 0, integer       |
| Two Way Meter Imported Energy Total  | Number | energy imported from the grid totally in Watt Hours, min-value = 0, integer   |
| Two Way Meter Exported Energy Total  | Number | energy exported to the grid totally in Watt Hours, min-value = 0, integer     |

#### SwitchingActuator
**Creation:**
Choose **Switch** (`SwitchingActuator`) as the device type.

**Use Case:**
You have a non-F@H switch (e.g. Shelly-Plug) in Home-Assistant and want to see the status in F@H **AND** also want to control from within F@H app.

**HA-Implementation:**
For this two work the two directions (HA -> F@H and F@H -> HA) need to be handled.

The direction `HA to F@H` needs to be handled like a WindowDoorSensor: A virtual switch will be shown in HA as a switch. Create an automation, which reacts on the state-changes of the real switch and update the virtual switch accordingly.

The direction `F@H to HA` shows up in HA as an event as F@H only **requests** a state-change in HA. If nothing is done, the state in F@H will just switch back after a few seconds. You have to create an automation, which reacts on the event, do everything what is needed in HA (e.g. decide if the real switch can really be switched off) and **finally** update the virtual switch accordingly.

> **Event types:** Since integration version
> [1.21.0](https://github.com/kingsleyadam/local-abbfreeathome-hass/releases/tag/1.21.0),
> the event fires `on` and `off`. Earlier versions fire `On` and `Off`, so
> compare with those until you update.

```yaml
alias: Test virtual switch event
description: Turns a virtual switch on or off based on the event received from F@H
triggers:
  - trigger: event
    event_type: state_changed
    event_data:
      entity_id: event.myvirtualswitch_myvirtualswitch
conditions: []
actions:
  - variables:
      value: "{{ trigger.event.data.new_state.attributes.event_type == 'on' }}"
  - choose:
      - conditions:
          - condition: and
            conditions:
              - condition: template
                value_template: "{{ value }}"
              - condition: state
                entity_id: switch.myvirtualswitch
                state: "off"
        sequence:
          - action: switch.turn_on
            target:
              entity_id: switch.myvirtualswitch
      - conditions:
          - condition: and
            conditions:
              - condition: template
                value_template: "{{ value == false }}"
              - condition: state
                entity_id: switch.myvirtualswitch
                state: "on"
        sequence:
          - action: switch.turn_off
            target:
              entity_id: switch.myvirtualswitch
mode: single
```

#### DimActuator

> **Availability:** Virtual dimmer support is included in integration version
> [1.16.0](https://github.com/kingsleyadam/local-abbfreeathome-hass/releases/tag/1.16.0)
> and later. Update the integration to get the Light entity for actual-state
> feedback and three Event entities for incoming control requests.

**Creation:**
Choose **Dimmer** (`DimActuator`) as the device type.

**Use Case:**
You have a non-F@H dimmable light (e.g. Philips Hue) in Home Assistant and want
to control it from the F@H app or a linked F@H wall switch, while also showing
its actual state and brightness in F@H.

**HA-Implementation:**
Like a SwitchingActuator, a virtual dimmer has two independent directions:
incoming requests from F@H and actual-state feedback from HA.

Each virtual dimmer channel provides the following entities:

| HA-Entity | Type | Purpose |
| --- | --- | --- |
| Virtual dimmer | Light | Report the actual on/off state and brightness to F@H |
| Virtual Dimmer Switch Request | Event | Receive `on` and `off` requests |
| Virtual Dimmer Dimming Request | Event | Receive relative dimming press/release requests |
| Virtual Dimmer Brightness Request | Event | Receive an absolute brightness request |

Entity IDs depend on your device names and entity registry. Replace the example
IDs below with those from your installation.

**HA to F@H: actual-state feedback**

Use `light.turn_on` on the virtual light to report that the real light is on.
Include `brightness` (1-255) or `brightness_pct` (1-100) to report its brightness.
Setting brightness also reports the virtual light as on. Use `light.turn_off`
to report that the real light is off; its last brightness is retained.
Home Assistant treats `light.turn_on` with brightness zero as a turn-off request.

For example, mirror a real brightness-capable light to the virtual light:

```yaml
alias: Mirror actual light to virtual dimmer
triggers:
  - trigger: state
    entity_id: light.actual_light
conditions:
  - condition: template
    value_template: "{{ states('light.actual_light') in ['on', 'off'] }}"
actions:
  - choose:
      - conditions: "{{ is_state('light.actual_light', 'on') }}"
        sequence:
          - action: light.turn_on
            target:
              entity_id: light.virtual_dimmer
            data:
              brightness: "{{ state_attr('light.actual_light', 'brightness') | int }}"
    default:
      - action: light.turn_off
        target:
          entity_id: light.virtual_dimmer
mode: restart
```

This trigger includes brightness-only changes. Unknown or unavailable real-light
states are not published as "off". Arrange an initial synchronization as well,
for example by running this automation's actions once both entities are available.

**F@H to HA: requests**

Requests do not change the virtual light's reported state automatically. Create
automations that act on the real light, then report its actual resulting state
back through the virtual light. Do not acknowledge a request as successful if
the real light did not accept it.

Listen for `state_changed` events from the relevant request entity, as in the
SwitchingActuator example above. Read the command from
`trigger.event.data.new_state.attributes.event_type`. Guard against entity
creation/removal and `unknown` or `unavailable` states before treating a state
change as a command.

| Request entity | `event_type` | Suggested action on the real light |
| --- | --- | --- |
| Switch Request | `on` | Turn on |
| Switch Request | `off` | Turn off |
| Dimming Request | `longpress_up` | Start increasing brightness |
| Dimming Request | `longpress_up_release` | Stop increasing brightness |
| Dimming Request | `longpress_down` | Start decreasing brightness |
| Dimming Request | `longpress_down_release` | Stop decreasing brightness |
| Brightness Request | `requested_brightness` | Apply the requested absolute percentage |

For absolute brightness, read the percentage (0-100, potentially fractional) from
`trigger.event.data.new_state.attributes.extra_data`. Pass a positive percentage
to the real light's `light.turn_on` action using `brightness_pct`; use
`light.turn_off` for zero.

Relative dimming requests do not contain an absolute brightness. Your automation
must implement the dimming behavior, for example by starting a repeating script
on press and stopping it on release. Add a timeout so a missed release cannot
leave the script running indefinitely.

Repeated commands are delivered as separate events. Unknown relative commands
and uninitialized requests do not produce events. Feedback updates do not
produce request events, so mirroring actual state back to the virtual light
does not create a command loop. No real light is linked or controlled automatically.
