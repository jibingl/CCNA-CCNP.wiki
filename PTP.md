# Precision Time Protocol

- PTP provides nanosecond-level accuracy using hardware timestamping.
- PTP requires dedicated, PTP-aware (IEEE 1588) switches and a local Grandmaster clock.

## Configuration

```
ptp {mode {boundary | e2etransparent | forward} | priority1 VALUE | priority2 VALUE}
                                                            128/0-255         128/0-255
```
> The `priority` are for best master clock selection. Lower values take precedence.