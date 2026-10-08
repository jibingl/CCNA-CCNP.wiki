# Precision Time Protocol

- PTP provides nanosecond-level accuracy using hardware timestamping.
- PTP requires dedicated, PTP-aware (IEEE 1588) switches and a local Grandmaster clock.

## Configuration

```
ptp {mode {boundary | e2etransparent | forward} | priority1 VALUE | priority2 VALUE}
                                                            128/0-255         128/0-255
```
> The `priority` are for best master clock selection. Lower values take precedence.

Modes | Description
---|---
`boundary` | Enable the switch to participate in selecting the best master clock. If no better clocks are detected, the switch becomes the grandmaster clock on the network and the parent clock to all connected devices. If the best master is determined to be a clock connected to the switch, the switch synchronizes to that clock as a child to the clock, then acts as a parent clock to devices connected to other ports.
`e2etransparent` | Also known as end-to-end transparent mode, for the switch to synchronize all switch ports with the grand master clock connected to the switch. This is the default clock mode. 
`forward` | For incoming PTP packets to pass through the switch as normal multicast traffic. This disables both boundary and end-to-end transparent mode.
 