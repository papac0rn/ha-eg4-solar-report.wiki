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
| **The report says "error"** | The error is shown in the verdict box. Usually the Monitor Center was busy: wait a few minutes and press Generate Report again. |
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
