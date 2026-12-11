# Marketing Dashboard Update Prompt

Update my “Marketing Dashboard 2026 (live)” Google Sheet using my Google Drive records and Facebook Ads data from the Meta Ads MCP.

- **Source folder:** https://drive.google.com/drive/u/0/folders/1R7_WlnLX8TGM75lFoklM9Y9N7V9-sUyO
- **Dashboard:** https://docs.google.com/spreadsheets/d/1y6Y3VKp5vD3BAsHFWokolZsI6a6_Z4GyTKvRenMpJzo/edit?gid=0#gid=0

## 1. Set the reporting period

Use the dates I specify. If I give no dates, use the current month through yesterday in Asia/Kuala_Lumpur. Display the date range on the dashboard and use MYR for monetary amounts.

## 2. Read the sources

Inspect the dashboard’s existing tabs, headers and formulas. In Drive, start with the “prospect-leads-dashboard” folder. Identify the records for leads, closed clients and sales, and check the latest date each source covers. If daily records and monthly summaries cover the same activity, use one to calculate and the other to cross-check.

## 3. Pull ad data from the Meta Ads MCP

Match the ad account and campaigns to the business in the Drive records. If several accounts are plausible and the records do not identify the correct one, ask me which account to use. Retrieve ad spend for the reporting period and record the account, dates and currency.

## 4. Calculate and display these eight metrics

For acquisition metrics, use the cohort of unique Facebook-ad leads created during the period. Count a lead as closed when the records confirm that it became a paying client by the reporting cutoff.

- **Leads** = unique Facebook-ad leads in the cohort.
- **Closed clients** = unique new paying clients from those leads.
- **Closing rate** = closed clients ÷ leads, shown as a percentage.
- **Ad spend** = total Meta spend for the selected campaigns and dates.
- **Cost per lead** = ad spend ÷ leads.
- **Cost per client** = ad spend ÷ closed clients.
- **ROAS** = sales revenue attributed to the selected ads during the period ÷ ad spend, shown as a multiple such as 3.2×. Label the attribution source and window.
- **Total sales** = revenue recorded across all channels during the period, with refunds or cancellations handled according to the sales records.

## 5. Handle gaps explicitly

If the available lead count comes only from Meta, label it “Meta-reported leads.” If client records cannot be matched to those leads, show closing rate and cost per client as N/A. If ad-attributed revenue is unavailable, show ROAS as N/A. Use zero only when the source confirms zero activity. If a denominator is zero or a source covers only part of the period, explain that beside the affected metric.

## 6. Update the linked spreadsheet in place

Put the eight metrics together in a summary and keep one history row per reporting period and ad-account scope. Use spreadsheet formulas for rates and costs so they recalculate when inputs change. On a repeat run, update the matching row. Preserve existing formulas, formatting and unrelated data.

## 7. Verify the saved update

Read the dashboard back, reconcile ad spend to Meta and total sales to Drive, and check the formulas against their inputs. Reply with the dashboard link, reporting period, ad account used and any metrics that still need data.
