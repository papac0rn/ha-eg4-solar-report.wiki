# Troubleshooting

## Setup

| Problem | Fix |
|---|---|
| **EG4 Solar Report isn't in the Add integration list** | Restart Home Assistant after downloading it in HACS, then refresh the browser page. |
| **"The Monitor Center rejected that username or password"** | Log in at [monitor.eg4electronics.com](https://monitor.eg4electronics.com) with the same details. If that works, check for a stray space at the end of the email. |
| **"Could not reach the Monitor Center"** | Check Home Assistant's internet connection, and try the other server choice if you normally log in somewhere else. |
| **"No inverters were found on this station"** | Your account can see the station but not its inverter. The installer may need to share it with your account. |
| **"This station is already set up"** | It's already added. Use Configure on the existing one. |

## Reports

| Problem | Fix |
|---|---|
| **The report says "error"** | The error is shown in the verdict box. Usually the Monitor Center was busy. |
| **"list index out of range"** | Update to 0.2.1 or newer and restart Home Assistant. Older versions could fail when the inverter's log had a gap. |
| **The battery's low time, per-leg grid voltage or heatsink details looked wrong** | Versions before 0.2.1 could be one reading off on a day with a gap in the log. Energy totals were right. Update, restart, then generate the report again. |
| **"EG4 refused the last request. Waiting until..."** | The report is holding off on purpose, because asking too often can lock an account out. Press Generate Report after the time shown. If it keeps happening, see [[Requests to EG4]]. |
| **"Home Assistant has no recorded history for..."** | The data source is Home Assistant history and those EG4 Web Monitor sensors are missing, turned off or left out of Recorder. Turn them on, or go back to Monitor Center export. |
| **The first days of a 7-day report are missing** | With Home Assistant history, the report goes back only as far as Home Assistant keeps history (10 days unless you changed it). |
| **"Sign in again" appears under Settings → Repairs or Devices** | Your EG4 password changed. Click it and enter the new one. |
| **Today's report shows only part of the day** | The Monitor Center has data up to its last upload. The table shows "through HH:MM". |
| **A report after an outage didn't run** | Check Configure: "Report after a grid outage" is on, and the off-grid sensor is picked. It runs 45 minutes after the grid returns. |
| **The report tab shows "Configuration error" / "Custom element doesn't exist"** | Fully close and reopen the Home Assistant app (or refresh the browser) after installing or updating. If your dashboard resources are managed in YAML, add `/eg4_solar_report_static/eg4-solar-report-card.js` as a `module` resource yourself. |
| **Charts show "Generate a report to see this chart"** | No report has run since Home Assistant started. Press Generate Report. |
| **Battery size looks wrong** | Configure → Usable battery capacity. Enter the right number, or 0 to work it out from the data. |
| **Temperatures are in the wrong unit** | Configure → Temperature unit → °F or °C. |
| **I get two notifications** | You have both the integration's Notify service option and your own automation. Clear one. |

## Still stuck?

Download diagnostics: Settings → Devices & services → EG4 Solar Report → ⋮ → **Download diagnostics**. Your login,
station and serial numbers are hidden in that file. Then
[open an issue](https://github.com/papac0rn/ha-eg4-solar-report/issues) and attach it.
