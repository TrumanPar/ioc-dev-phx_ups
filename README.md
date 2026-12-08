# QUINT4 UPS IOC

EPICS Modbus TCP IOC for the Phoenix Contact QUINT4-UPS/24DC/24DC/10/EIP
(2907069).

## Configuration and operation

Configure `BASE`, `HOST`, `PORT` (normally 502), and `SCAN` in a child
configuration, for example [ioc-tst-ups-01.cfg](children/ioc-tst-ups-01.cfg).
The IOC uses Modbus unit 1, function 3 for reads and function 16 for writes.

Registers were determined from the manual, which can be found on Phoenix Contact's
website. This IOC was tested for the 'EIP' UPS version which supports Ethernet/IP.
While intended for communication to an industrial PLC, this unit supports modbus/TCP
and thus can be easily polled via an IOC.

The screen has Diagnostics, UPS settings, and Alarms and warnings tabs.

### Startup and autosave

**IOC startup writes settings to the UPS.** Autosave restores `upsSettings.sav` before the output records process. This makes it so records are overwritten if they are edited from outside the IOC (via the web interface) while the IOC is off.

On first startup without a save file, successfully read device values are
processed and saved. A record missing in the save file is essentially skipped, and the IOC falls back to whatever is saved locally on the UPS. Therefore, if an autosave entry is missing, it won't stop other records from being restored. Undefined outputs are not written to the UPS and EPICS clamps out-of-range setpoints to their drive limits.

### IOC temperature alarms

These are local EPICS alarms, separate from UPS controller alarms. Their limits are autosaved and do not write to the UPS.

| Measurement | Low limit | High limit | Alarm PV |
|---|---|---|---|
| Battery | `BAT:TEMP:LOW` | `BAT:TEMP:HIGH` | `BAT:TEMP:ALARM` |
| UPS | `TEMP:LOW` | `TEMP:HIGH` | `TEMP:ALARM` |

Each limit is clamped to 10–50 °C when processed, including at startup after
autosave restore. Limits start undefined without saved values. Set low strictly
below high. The alarm is MAJOR when temperature is outside the limits. Missing, non-finite, equal, or inverted limits produce INVALID, but are not rejected. The temperature PV inherits alarm severity, so its screen reading changes color.

### Readbacks and status

Measurements and setting readbacks use engineering units. For 16-bit numeric
readbacks, asynInt32 is used for the record's `.RVAL` field, and likewise scaled and saved in `.VAL`. This reduces the number of records needed.
Battery module parameters are currently read-only, while the UPS paramters can be configured.
32-bit values use low-word-first (`UINT32_LE`). These are also unsigned, so asynFloat64 is used to store it.

The digital I/O registers (DO1 Alarm, DO2 On Battery, DO3 Ready, and DI1 Remote) can be configured using their respective `:CODE` bitmask records. These allow users to change the conditions for a high signal. They are not exposed on the screen so it is not easily changed (you would have to know what you're doing), nor are they automatically decoded from the bitmask record. Therefore, there is no easy way to tell what conditions are being used. Reccomendation is to keep it at defaults. `STATUS:INTERFACE` is the underlying I/O and indicator bitmask, and has nothing to do with network interface status (to be clear). The screen's battery bargraph displays sampled LED bits from this bitmask record, and is not calculated from the SOC.

The Alarms and warnings tab lists individual conditions behind the collective warning and alarm indicators.
