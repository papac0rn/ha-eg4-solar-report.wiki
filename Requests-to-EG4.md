# Requests to EG4

EG4 hasn't published a request limit, but some owners report being locked out for a day after software asked too often.
So this integration asks for very little:

- **It never polls in the background.** It only contacts EG4 when a report runs: when you press Generate, once a week, or
  after an outage, if you turned those on.
- **One download per report**, plus a sign-in when needed. If EG4 Web Monitor isn't installed, one more request reads your
  battery limits. The inverter's grid limits are read about once a month (three requests).
- **Pressing Generate again** while a report is being built does nothing, and the same report within 5 minutes reuses the
  log it already has.
- **If EG4 refuses a request, it waits**: 5 minutes, then 30 minutes, then 2 hours if it keeps refusing. Restarting Home
  Assistant doesn't skip the wait.

## No requests at all: use your Home Assistant history

If you have [EG4 Web Monitor](https://github.com/joyfulhouse/eg4_web_monitor), open **Configure → Data source** and pick
**Home Assistant history**. The report is then built from the sensor history you already have and asks EG4 for nothing.
EG4 Web Monitor keeps its own connection to EG4, so its polling settings still matter.

Good to know:

- It goes back only as far as Home Assistant keeps history (10 days unless you changed it).
- Energy per array is worked out from each array's power, then matched to the inverter's own daily total.
- It can catch short warnings the EG4 log misses, but counts each one as a full 5-minute sample.
- Battery cell spread is the widest one inside a single pack, so it can read lower than the EG4 log.
- The energy counter cross-check shows "No data", because those counters aren't in the sensors.
- The grid trip voltage is the last one read from your inverter, or 264 V if it was never read. You can set it yourself.
- Over a week on a FlexBOSS 21, solar matched the EG4 log within 0.1 kWh a day per array. If a key sensor is missing on
  your model, the report stops and names it. Please open an issue if that happens.
