# NYC Subway Reliability (2023–2025): How Often, Why, and How Long Riders Are Disrupted

**Jonathan Tam** · Capstone project · Python · pandas · AI classification (Claude) · Tableau

I turned three years of raw MTA service alerts into a clean dataset of **56,578 unplanned subway incidents**, classified each one by cause with AI, and analyzed how often, why, and for how long NYC subway riders are disrupted.

**[View the interactive Tableau dashboard](https://public.tableau.com:9443/views/NYCSubwayDisruptions20232025/NYCSubwayDisruptions20232025?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

![Share of incidents and median alert duration by cause](images/cause_share_vs_duration.png)

---

## Key findings

| Question | Finding |
| --- | --- |
| **How often?** | 56,578 unplanned incidents in 2023–2025, about **52 a day**. Weekdays average 57 a day vs. 40 on weekends. |
| **When?** | Incidents follow the commute, peaking at **5 PM** with a second peak at **8 AM**. |
| **Where?** | The **A, 2 and F** lines have the most incidents. About 24% of the A's are routine bridge openings; without them, the 2 and F lead. |
| **Why?** | **Train and car problems** are the top cause (26%), followed by police incidents (17%) and brake activations (14%). |
| **How long?** | Common causes clear fast (median **9 minutes** for train and police incidents), while rarer **signal problems** last a median **57 minutes**. |

**Recommendations:** add a cause category to every alert, target equipment failures on the busiest lines, say why the brakes went into emergency, and tell riders how long to expect in the first alert.

**Next step:** a classification model (LightGBM) that predicts from the first alert whether an incident will clear in under 15, 15–30 or 30+ minutes.

---

## What I did

### 1. Cleaned the raw data
- Started from **137,705 alert updates** for NYCT Subway, January 2023 to December 2025.
- **Converted timestamps from UTC to New York time.** Without this, the daily peak falsely shows up at 9 PM instead of 5 PM.
- Removed 20 internal test alerts and repeated boilerplate text.
- **Combined updates into incidents** by event ID, with start time, end time, number of updates, affected lines and duration.
- Merged express variants into their lines (6X → 6, 7X → 7, FX → F) and removed a non-subway bus route.

### 2. Classified causes with AI
- The MTA alert feed has **no cause field**, so I used **Claude (Opus 5.5)** to assign each incident one of 16 cause categories, guided by written definitions and rules.
- I compared it with a **keyword-based classifier** I built: the two agreed on about **97%** of incidents.
- I **hand-checked 100 incidents** (50 where the methods agreed, 50 where they disagreed). Estimated overall accuracy is **about 99%**, likely between **92% and 99.5%** given the small sample.

### 3. Analyzed and visualized
- Measured incidents by line (with and without bridge openings, and per route mile), by hour and day, and by cause.
- Measured alert duration with the median, IQR and 90th percentile, since a few multi-hour incidents would skew an average.
- Built an **interactive Tableau dashboard**: click a line or an hour to filter every chart.

---

## Repository contents

```
├── data/
│   ├── mta_subway_alerts_2023_2025_clean.csv
│   ├── mta_subway_routes_long.csv
│   └── mta_subway_lines.geojson
├── notebooks/
│   └── Clean_and_Categorized_MTA_Subway_Alerts_2023_2025.ipynb
├── outputs/
│   └── (statistics tables used in the paper)
├── images/
│   └── cause_share_vs_duration.png
└── README.md
```

### `data/`
| File | What it is |
| --- | --- |
| `mta_subway_alerts_2023_2025_clean.csv` | **The main cleaned dataset.** One row per incident (event). Includes all categories; filter out `Planned work`, `Service notice (no incident)` and `Test / internal message` to get the 56,578 unplanned incidents. |
| `mta_subway_routes_long.csv` | One row per incident **per affected line** (`event_id`, `route`). Used for line-level counts and to connect incidents to the map. An incident on several lines appears once per line. |
| `mta_subway_lines.geojson` | Subway line shapes and route length in miles (`route`, `service_name`, `length_mi`), used for the map and incidents per mile. |

**Columns in `mta_subway_alerts_2023_2025_clean.csv`:**

| Column | Meaning |
| --- | --- |
| `event_id` | MTA event ID that links all updates about one incident |
| `category` | Cause assigned by the AI classifier (for example `Signal problems`) |
| `alert_summary` | The alert text that determined the cause |
| `start_ts` | First alert update, New York time |
| `end_ts` | Last alert update, New York time |
| `duration_min` | Minutes from first to last update (alert time, not rider delay) |
| `route` | Lines affected, comma-separated |
| `n_updates` | Number of alert updates; duration is only measurable when this is 2 or more |

### `notebooks/`
The full pipeline: loading the raw alerts, cleaning, combining updates into incidents, the keyword classifier, comparing it with the AI labels, the hand-check sample, exporting the clean files, and the statistics used in the paper.

### `outputs/`
CSV tables behind the paper's figures and tables: incidents by line (with and without bridge openings, per mile), duration by cause, single-update incidents, equipment incidents at evening rush vs. other times, and incidents by hour for weekdays vs. weekends.

---

## Data sources
- **Raw alerts:** [MTA Service Alerts: Beginning April 2020](https://data.ny.gov/d/7kct-peq7), NY Open Data. The raw file (about 147 MB) is not stored in this repo because it is over GitHub's size limit. Download it from the link above to re-run the notebook from scratch.
- **Line shapes:** [MTA Subway Service Lines](https://data.ny.gov/d/s692-irgq), NY Open Data.

## Limitations
- Alerts record what riders were told, not every delay, and don't show how many riders were affected.
- Duration measures how long an alert stayed active, not passenger delay. About 24% of incidents have one update and no measurable duration.
- 14 of 1,096 days are missing from the MTA archive.