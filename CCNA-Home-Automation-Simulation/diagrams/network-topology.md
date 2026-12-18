# Home automation network simulation

```mermaid
flowchart TB
    ISP[WAN / ISP cloud] --- R[Edge router]
    R --- SW[Access switch]
    SW --- HUB[Home automation controller]
    SW --- PC[Administration PC]
    SW --- AP[Wireless access point]
    AP --- PHONE[Mobile control device]
    HUB --- LIGHT[Smart lighting endpoint]
    HUB --- SENSOR[Sensor endpoint]
    HUB --- HVAC[HVAC / thermostat endpoint]
```

This is a conceptual illustration for the home automation networking project. It is not a screenshot or an exact reproduction of a Packet Tracer topology. Change the device labels and links to match the topology you built.
