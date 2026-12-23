# Competitive Pricing Intelligence

An n8n workflow that reads competitor pricing pages, uses Gemini to extract their plans, compares them with the last saved snapshot, and reports what changed.

This is a demo. It was tested on live pricing pages. The Slack and email steps are included but switched off, and have not been tested.

## Flow

```mermaid
flowchart LR
  A["Daily Schedule<br/>or Run Now"] --> B["Build Competitor List"] --> C["Fetch Pricing HTML"] --> D["Clean Page Text"]
  D --> E["Extract Pricing Plans<br/>(Gemini)"] --> F["Fetch Baseline Pricing"] --> G["Compare vs Baseline"]
  G --> H["Save Snapshot"] --> I["Build Change Report"] --> J["Save Report"] --> K{"Any Changes?"}
  K -. yes .-> L["Post to Slack<br/>(switched off)"]
  K -. yes .-> M["Send Email Report<br/>(switched off)"]
```

## What each step does

| Node | Purpose |
|---|---|
| Daily Schedule / Run Now | Runs every day at 08:00 once published, or on demand |
| Build Competitor List | The list of `{ name, url }` to check |
| Fetch Pricing HTML | Downloads each page. Up to 3 tries, and keeps going on errors |
| Clean Page Text | Turns the page into plain text, up to 15,000 characters |
| Extract Pricing Plans | `gemini-3.5-flash-lite` returns each plan's name, price, currency, billing period and features |
| Fetch Baseline Pricing | Loads the saved snapshots |
| Compare vs Baseline | Finds price changes, new plans and removed plans against the latest snapshot |
| Save Snapshot | Saves today's plans |
| Build Change Report / Save Report | Writes one report for all competitors and saves it |
| Any Changes? | Continues to the alerts only if something changed |
| Post to Slack / Send Email Report | Sends the report. Switched off |

## Test results

Run in n8n on December 23, 2026 (UTC), on the Zapier, Airtable and n8n pricing pages.

| Case | Expected | Result |
|---|---|---|
| Prices unchanged since the last run | "No changes", no alert | Pass |
| Made-up older prices as the baseline | Finds the price change, new plan and removed plan, and goes to the alert steps | Pass |
| Page with no readable prices (Make) | Reports that it could not read the page, and does not count it as a change | Pass |
| Price shown per month but billed annually | Labelled "monthly, billed annually" | Pass |

Not tested: Slack and email delivery, and the daily schedule.

## Setup

1. **Import** `competitive-pricing-intelligence.json` into n8n.
2. **Gemini:** add a Google Gemini API credential and select it in **Gemini Extractor**.
3. **Snapshots:** create an n8n data table and select it in **Fetch Baseline Pricing** and **Save Snapshot**. Columns: `competitor`, `plans_json` and `checked_at` (text), and `plan_count` (number).
4. **Reports:** create a second data table and select it in **Save Report**. Columns: `run_at` and `report` (text), and `changes_count` (number).
5. **Competitors:** edit the list in **Build Competitor List**.
6. **Test:** click **Run Now** twice. The first run saves a snapshot. The second should report no changes.
7. **Alerts (optional, not tested):** add Slack and Gmail credentials, set the channel and recipient, then switch on **Post to Slack** and **Send Email Report**.

## Limits

- Pages that load prices with JavaScript or block bots may come back with no prices.
- If a page's text shows only the annual-billing price, that is the price it tracks.
- Plans are matched by name, so a renamed plan shows up as one removed and one new.
- Every run adds a snapshot, so the table grows over time.
