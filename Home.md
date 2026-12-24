# EG4 Solar Report

**Is my solar system healthy?** EG4 Solar Report answers that in plain English, inside Home Assistant.

It reads your EG4 inverter's own log, from the EG4 Monitor Center or from your Home Assistant history, runs 22 checks on
it, and gives you one of three answers:

| | Means | Example |
|---|---|---|
| 🟢 **Healthy** | Nothing needs you | A normal sunny week |
| 🟡 **Watch** | Worth keeping an eye on | Grid voltage close to the trip point on one afternoon |
| 🔴 **Act** | Something needs attention | A battery pack offline |

Every finding says what was seen, why it matters, and **what to do**.

## Start here

1. **[[Setup Guide]]**: install it and answer the setup screens (about 10 minutes, no YAML)
2. **[[Dashboard Guide]]**: the one-press dashboard, and how to add the report to your own dashboards
3. **[[Checks Explained]]**: what each of the 22 checks looks at, and how codes are judged
4. **[[Requests to EG4]]**: how often it contacts EG4, and how to make that zero
5. **[[Troubleshooting]]**: when something doesn't work

## How it works

```
EG4 Monitor Center ──(your login, once per report)──► Home Assistant
   inverter log, every 4 min                           EG4 Solar Report
                                                        ├─ 22 checks → Healthy / Watch / Act
                                                        ├─ findings + "What to do"
                                                        ├─ alarm, temperature and MPPT panels
                                                        └─ 7 charts
```

- It reads the same log you can export by hand from the Monitor Center website, so nothing extra is installed on the
  inverter.
- It never polls EG4 in the background. See [[Requests to EG4]].
- It remembers warnings from earlier reports, so it can tell a one-off from a pattern.
- It runs when you press **Generate Report**, weekly on a day you pick, or after a grid outage.
- If you already use the **EG4 Web Monitor** integration, keep it. This one reads your battery size and settings from it.

## Quick links

- [GitHub repository](https://github.com/papac0rn/ha-eg4-solar-report)
- [Report a problem](https://github.com/papac0rn/ha-eg4-solar-report/issues)
- [Buy Me a Coffee](https://buymeacoffee.com/papac0rn)

## Credits

- [pylxpweb](https://github.com/joyfulhouse/pylxpweb) by joyfulhouse: the EG4 Monitor Center client, the export parser and the fault and warning code names
- [EG4 Web Monitor](https://github.com/joyfulhouse/eg4_web_monitor) by joyfulhouse: the battery details this report reads from its sensors

## Disclaimer

Unofficial access to the EG4 Monitor Center. Not affiliated with or endorsed by EG4 Electronics. It may break if EG4
changes their website.
