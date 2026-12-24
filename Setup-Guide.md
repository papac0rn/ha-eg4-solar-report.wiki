# Setup Guide

This takes about 10 minutes. You don't need to edit any files.

## Before you start

You need:

- **Home Assistant** (2025.1 or newer)
- **HACS**, the Home Assistant Community Store. If you don't have it yet, follow
  [the HACS install guide](https://hacs.xyz/docs/use/download/download/) first.
- Your **EG4 Monitor Center login**: the email and password you use at
  [monitor.eg4electronics.com](https://monitor.eg4electronics.com). Check that it works on the website first.

## Step 1: Add it to HACS

**The easy way:** on the [repository page](https://github.com/papac0rn/ha-eg4-solar-report), click the blue
**Open your Home Assistant instance and open this repository in HACS** button. Your Home Assistant opens; click **Add**.

**By hand:**
1. Open **HACS** from the Home Assistant sidebar.
2. Click the **⋮** menu (top right) → **Custom repositories**.
3. Paste `https://github.com/papac0rn/ha-eg4-solar-report`, pick **Integration** as the type, click **Add**.

## Step 2: Download it

1. In HACS, search for **EG4 Solar Report** and open it.
2. Click **Download** (bottom right), then **Download** again.

## Step 3: Restart Home Assistant

Settings → **⋮** (top right) → **Restart Home Assistant** → **Restart**. Wait a minute for it to come back.

> A restart briefly stops all of Home Assistant, so pick a moment when nothing important is running.

## Step 4: Add the integration

Settings → **Devices & services** → **+ Add integration** (bottom right) → search **EG4 Solar Report**.

The setup asks a few questions. Most answers are already filled in; you can usually just click **Submit**.

### Screen 1: EG4 Monitor Center account

Enter your own EG4 Monitor Center account. It's the same login you use on the Monitor Center website (if you also use the EG4 Web Monitor integration, it's the account you gave that one too).


| Field | What to enter |
|---|---|
| Server | **EG4 Monitor Center (US)** for most owners. Pick a Luxpower server only if that's the site you log in to. |
| Username | Your Monitor Center login |
| Password | Your Monitor Center password |

It signs in right away to check. If it says the login was rejected, try the same details on the website.

### Screen 2: Your station

Only shown if your account has more than one station (site). Pick the one this report is for.

### Screen 3: Your system

| Field | What it means |
|---|---|
| Inverters to include | Leave them all ticked |
| System type | Detected from your inverter. Change it only if it's wrong. |
| Inverters in parallel | How many inverters work together (1 for most homes) |
| GridBOSS installed | Tick if you have an EG4 GridBOSS |

### Screen 4: Battery (usually skipped)

The battery size and number of packs are found automatically, from the EG4 Web Monitor integration if you have it, or
from your battery itself. You only see this screen if neither reports them.

| Field | What to enter |
|---|---|
| Usable battery capacity | Your battery size in kWh. Enter **0** and it is worked out from your data. |
| Number of battery packs | How many battery modules you have |
| Discharge limit per pack | Leave at **0**; it's learned from your data |
| Maximum cell voltage | **3.65 V** for LiFePO4 batteries (all EG4 batteries) |

### Screen 5: Solar arrays and inverter limits

| Field | What to enter |
|---|---|
| Array names | One name per solar input (MPPT), in order, separated by commas, for example `South,East,West`. These names label the charts: "MPPT1 · South". |
| MPPT input current limits | Filled in for known models. Leave it as is. |
| Maximum PV input voltage | Filled in for known models. 0 skips the check. |
| AC output ceiling | Filled in for known models. 0 skips the check. |

### Screen 6: Grid and rates

| Field | What to enter |
|---|---|
| Import rate | What you pay per kWh, in dollars (for example `0.12`) |
| Export credit | What you're paid per kWh sent to the grid (0 if nothing) |
| Monthly service charge | Your fixed monthly charge. It's left out of the "solar value" figure. |
| Utility name | Optional. Used in advice like "ask your utility about line voltage". |
| Nominal grid voltage | **240** for US homes |
| High-voltage Watch / Act | Leave at **0** (automatic). The report reads the trip from your inverter and warns 4 V below it. Enter a voltage only to override it |

Click **Submit**.

### Screen 7: Where should the report go?

| Choice | What happens |
|---|---|
| **A new Solar Report dashboard in the sidebar** | The easiest. A **Solar Report** entry appears in the sidebar. |
| **A tab on** one of your dashboards | The report is added as a **Solar Report** tab at the end of that dashboard. Your other tabs aren't touched, and a copy of the dashboard as it was is kept. |
| **Don't add it to a dashboard** | For people building their own cards. |

Click **Submit**. A notification tells you where the report went.

## Step 5: Find the report

Open the dashboard you picked (or **Solar Report** in the sidebar). To move it later: Settings → Devices & services → EG4 Solar Report → **Configure** → **Report location**. If you ever delete it, put it back by opening **Configure** and saving: the report is placed again where you chose. The **Create Dashboard** button (on the device page, under Configuration) only creates or rebuilds the integration's own **Solar Report** dashboard; it never edits your other dashboards.

## Step 6: Run your first report

Open **Solar Report** and press **Generate Report**. It takes about half a minute to download and check your data.
Pick **7 days** for a weekly view.

## Optional: settings you can change later

Settings → Devices & services → EG4 Solar Report → **Configure**:

- **Data source**: the EG4 Monitor Center log (most complete), or your Home Assistant history (asks EG4 for nothing, needs
  EG4 Web Monitor). See [[Requests to EG4]].
- **Weekly report**: turn it on and pick the day and time (for example Sunday 21:00).
- **Report after a grid outage**: pick a sensor that is on while you're off-grid (the EG4 Web Monitor integration has
  one). The report runs 45 minutes after the grid returns, so EG4's cloud has time to catch up.
- **Notifications**: a notify service such as `notify.mobile_app_your_phone`, and which ratings push (Act by default).
- **Known issues**: check IDs to report as Info instead of Watch or Act, once you know about something.
- **Battery**: correct the size, pack count or per-pack limit found at setup.
- **Temperature unit**: °F or °C. A second screen sets the temperature warning levels in that unit.
