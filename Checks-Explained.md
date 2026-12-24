# Checks Explained

Every report runs the same 22 checks. Each one is rated:

- 🟢 **OK**: passed
- 🔵 **Info**: worth knowing, nothing to do
- 🟡 **Watch**: keep an eye on it
- 🔴 **Act**: needs attention
- ⚪ **No data**: couldn't be checked, because the inverter or data source doesn't log it. It never counts as a pass

The overall verdict is the worst rating: any Act makes the report **Act**, any Watch makes it **Watch**, otherwise it's
**Healthy**.

## Grid

| Check | What it looks at | Rated |
|---|---|---|
| Outages and blips | Samples where the grid was missing | Watch if there were any |
| Transient-failure signature | Warnings W016, W017 and W018 (no grid, voltage and frequency out of range) | Act |
| High grid voltage | Peak line voltage against your inverter's own over-voltage trip, read from the inverter (each stage's voltage and time, the 10-minute moving-average limit, the reconnect window, and the volt-watt curve when it has one). Hours over the 254 V ANSI service limit are listed for reference | Watch from 4 V under the trip, or when the 10-minute average gets within 2 V of the moving-average limit; Act at the trip, or on a W017 grid over-voltage code. If the settings can't be read, 264 V is assumed and the report says so |
| Low grid voltage | Lowest line voltage while the grid was up | Watch under 92 % of nominal, Act under 88 % |
| Grid frequency | Range of grid frequency | Watch beyond ±0.5 Hz, Act beyond ±0.7 Hz |

High voltage while exporting is common at the end of a long line. The report fits how many volts rise per kW you
export, and the voltage with no export, so you can tell your utility "about 248 V with no export, 0.76 V more per kW".

## Battery

| Check | What it looks at | Rated |
|---|---|---|
| Pack-dropout signature | Warnings W004 and W027 together (battery blocked plus battery open circuit) | Act |
| All packs online | The BMS charge and discharge limits. A missing pack cuts both by one pack's worth (both fall to 0 on a lost battery link). If only the discharge limit drops while the charge limit stays full, every pack is online and the BMS is limiting current on purpose, usually because the cells are cold (below about 16 °C). | Act for a missing pack or lost link, with when it came back. Info for a cold or BMS limit; Watch if it drops to a quarter or less, since that can cap the house |
| Cell balance | Gap between the highest and lowest cell, and one-sample dips that can't be real | Watch for a dip; Watch over 100 mV, Act over 200 mV |
| Cell voltage limits | Highest and lowest cell against 3.65 V | Watch within 20 mV of the limit, Act at it |
| Cell temperature | Cell temperatures, and charging below freezing | Watch and Act levels in Configure |
| State of health | The BMS's SOH | Watch under 90 %, Act under 80 % |
| Grid carrying load while the battery sits out | Big loads (9 kW or more, like an EV charger) carried by the grid, and how much the battery could have given above its floor | Info if the grid supplied a lot during them |

## Inverter

| Check | What it looks at | Rated |
|---|---|---|
| Fault codes | Every fault bit (E000–E031), decoded | See *How codes are judged* |
| Warning codes | Every warning bit (W000–W031), decoded | See *How codes are judged* |
| Heatsink temperature | Peak heatsink temperature. Heatsink 1 running a few degrees warmer than 2 and 3 overnight is shown for reference; it's normal, because heatsink 1 carries battery current | Watch at 95 °C (203 °F), Act at 105 °C (221 °F), or Act on a W013 / E025 temperature code |
| Output ceiling | Minutes at the inverter's AC limit | Watch at an hour or more |
| MPPT current | Each string's current against its MPPT input limit | Info near the limit, Watch over it |
| PV string voltage | Highest string voltage against the input limit | Watch at 95 %, Act at 100 % |

## Arrays and data

| Check | What it looks at | Rated |
|---|---|---|
| Array balance | Each array against its own usual output at the same time of day, in clear sun only (MPPT1 is the reference). East and West see cloud at different times, so daily totals aren't compared | Watch when one array is under 60 % of usual for 30 minutes on two days in a row while the others hold; Info for one-day or all-together dips; No data until there are enough clear days to compare |
| Open string | A string reading under 50 V for 30 minutes while another array is above 300 V and making over 1 kW | Act |
| Logger gaps | Missing samples. The charts leave a break where the gap is | Info for short gaps, Watch for long ones |
| Energy counter cross-check | Daily counters added up against the lifetime counters | OK within 0.5 % |

## How codes are judged

Every fault, warning and BMS code is decoded into a name, a plain meaning, likely causes and what to do. Then each one
is judged:

- **One-off (transient):** seen once or twice, for 10 minutes or less. If it happened during a grid event, a voltage
  swing or the sunrise mode change, it's **OK**, for example "W017 for 4 min during a grid voltage excursion, cleared on
  its own". With no reason around it, it's **Info**.
- **Repeating (persistent):** three or more times, or lasting over 30 minutes. It gets that code's rating, usually
  Act.
- **A pattern:** came up on three or more days in the last 30, even if each time was short. It's at least **Watch**, and
  the report lists the dates. For example, an insulation warning on a few damp mornings. Codes that a grid event or a
  voltage swing explains don't count. The report learns this as it runs, so the first few reports can't show a pattern.
- **Unknown:** a code not in the table is shown as "Unknown code" and rated **Watch**. It's never ignored.

The chips at the top of the report show only what stands out. The alarm panel lists every type, including the clear ones.

## Notes

Besides the checks, the report adds notes such as your overnight baseload, a night when the battery hit its floor,
and a drift in one array's share of the harvest as the seasons change. Notes are Info.

## Known issues

If you already know about something, for example high line voltage your utility is working on, add its check ID under
Configure → **Known issues** (for example `grid_high_voltage`). It's then reported as Info instead of Watch or Act.
