# Dashboard Guide

## Where the report goes

The last setup screen asks where to put it: a new **Solar Report** dashboard in the sidebar, a **Solar Report tab** on a
dashboard you already have, or nowhere. Change it any time under **Configure → Report location**.

The report card comes with the integration, so there is nothing else to install. From the top:

1. **Verdict**: a green, amber or red box with the one-sentence answer, the numbered **What to do** list, and chips for
   anything that stands out
2. **Report controls**: period (Today or 7 days), end date, Generate Report, last run
3. **Readout**: harvest per MPPT, house load, export, import, value, battery, grid volts, heatsink
4. **Alarm status**: fault codes, warning codes, BMS alarms, packs online, grid events, over-voltage hours
5. **Temperatures**: heatsinks, inverter and cells (and the battery, if your inverter logs a live reading), with min, typical and max
6. **Findings**: what was seen, and what it means
7. **Seven charts**
8. **Day by day**: one row per day, with a total
9. **All checks**: the 22 checks and their results

The **Create Dashboard** button (device page, under Configuration) creates or rebuilds the integration's own **Solar
Report** dashboard, and nothing else: any user can press a button, so it never edits a dashboard you made. If your
report is a tab on one of your dashboards, rebuild it from **Configure** instead: saving the settings puts the Solar
Report tab back (only that tab, never your other tabs). If you customise the report page, copy your changes first.

## Diagnostics is not the report

**Download diagnostics** saves a technical file for bug reports (logins and serials hidden). The report itself is the
dashboard page.

## The charts

| Entity | Chart |
|---|---|
| `image.<station>_chart_harvest` | Daily harvest, stacked by MPPT |
| `image.<station>_chart_energy` | Daily house load, export and import |
| `image.<station>_chart_pv_ac` | Solar (DC) vs. inverter AC output, with the AC ceiling |
| `image.<station>_chart_grid_voltage` | Line voltage with the watch and trip lines |
| `image.<station>_chart_soc` | Battery state of charge, with its floor |
| `image.<station>_chart_cell_voltage` | Highest and lowest cell voltage |
| `image.<station>_chart_temperatures` | Heatsinks and battery temperature |

They're redrawn every time a report runs. To add one to any dashboard:

```yaml
type: picture-entity
entity: image.my_station_chart_harvest
show_name: false
show_state: false
```

## A small verdict card for your main dashboard

```yaml
type: markdown
content: >
  {% set s = states('sensor.my_station_report') %}
  <ha-alert alert-type="{{ {'healthy':'success','watch':'warning','act':'error'}.get(s, 'info') }}"
  title="Solar: {{ s | upper }}">{{ state_attr('sensor.my_station_report', 'summary') }}</ha-alert>
```

Replace `my_station` with your station's name as it appears in your entity IDs.

## Your own notification automation

Every finished report fires the event `eg4_solar_report_generated`. Its data includes `verdict`, `range`, `counts` and
`new_findings` (findings that weren't in the previous report). For example, to push only new Act findings:

```yaml
alias: Solar report act alert
triggers:
  - trigger: event
    event_type: eg4_solar_report_generated
conditions:
  - condition: template
    value_template: "{{ trigger.event.data.new_findings | selectattr('severity', 'eq', 'act') | list | count > 0 }}"
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "Solar report: {{ trigger.event.data.verdict }}"
      message: >
        {{ trigger.event.data.new_findings | selectattr('severity', 'eq', 'act')
           | map(attribute='title') | join(', ') }}
```

If you use your own automation like this, leave the integration's own **Notify service** option empty so you don't
get two pushes.
