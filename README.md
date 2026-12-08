# Meralco Bill Tracker

*See why your bill changed, what next year will cost, and where to save.*

A Power BI report and Excel data model that turns Meralco statements of account into plain-language answers for households and businesses: why the bill went up, what the next 12 months will likely cost, whether a budget is enough, and which appliances drive the bill.

> **Unofficial project.** Not affiliated with, endorsed by, or connected to Manila Electric Company (Meralco). "Meralco" is used only to describe the bills this tool reads.

---

## What the report answers

| Page | Question |
| --- | --- |
| **Overview** | How much are we paying, and why is it going up? |
| **Forecast** | What will the next bill and the next 12 months cost? |
| **Budget planner** | Is our budget enough, and how much electricity does it buy? |
| **Usage target** | How far are we from our monthly kWh target, and what is it worth? |
| **Appliances** | Which appliances drive the bill, and what if we use them less? |
| **Details** | Every bill and payment, for checking against the statements |
| **Bill details** (drill-through) | Why was *this* bill what it was? |

Every page follows the same layout, based on *Storytelling with Data* (Cole Nussbaumer Knaflic): a headline sentence with the conclusion, three KPIs with comparisons, and charts with action titles, grey by default and orange for the point. Headlines and titles are DAX measures, so they rewrite themselves with every new bill.

## Demo data

`data/Meralco_Bill_Tracker_Demo.xlsx` contains 13 real Meralco bills (Nov 2025 – Nov 2026) for one Commercial GS-A account. **The kWh, peso amounts and rates are real; every identifier has been replaced**: account number, invoice and reference numbers, service address and payment branches. The appliance list is sample data.

## Getting started

**Requirements:** Power BI Desktop (recent version, with *Power BI Project (.pbip)* support) and Excel.

1. Download or clone this repository, for example to `C:\meralco-bill-tracker\`.
2. Open `powerbi/Meralco/Meralco.pbip` in Power BI Desktop.
3. Go to **Home → Transform data → Edit parameters** and set **ExcelFilePath** to the full path of the workbook, e.g. `C:\meralco-bill-tracker\data\Meralco_Bill_Tracker_Demo.xlsx`.
4. Click **Refresh**.

## Using your own bills

Make a copy of the workbook outside the repository (see *Privacy* below), then:

1. **Accounts** sheet: one row per account. CAN, a label, customer class (Residential, Commercial GS-A or GS-B), monthly kWh target, and optionally an annual budget.
2. **Bills**, **BillLines**, **Payments**: one row per bill, one row per charge line, one row per payment, copied from page 2 of each statement. Keep the `ComponentStd` names used in the sample rows. Each bill's lines should add up to its *Charges for this billing period*.
3. **MonthlyConsumption**: monthly kWh, including the history chart printed on the bill.
4. **Appliances** (optional): your appliances with watts and hours a day. The report shows how much of your bill the list explains.
5. **Settings** (optional): the hot months, and a OneDrive/SharePoint link to your workbook for the *Edit my appliances* button.
6. Point **ExcelFilePath** at your copy and refresh.

The workbook's **README** sheet explains every column.

## Repository layout

```
data/      Demo workbook (anonymised)
powerbi/   Power BI project (.pbip): report and semantic model as text files
docs/      Presentation narrative: page-by-page walkthrough and talking points
```

## Privacy

Meralco bills carry your name, address, account number and meter number. **Never commit your real bills or your real workbook to a public repository.**

- Keep your own workbook and PDFs outside the repository folder, or in the git-ignored `private/` folder.
- The `.gitignore` blocks PDFs, `private/`, and Power BI's local cache (`.pbi/`, `cache.abf`), which holds a full copy of the data.
- Check screenshots before sharing them: the report shows the account label.

## Roadmap

- **PDF parser**: a Python script that reads Meralco PDF statements (they are text-based) and writes the Excel tables, checking each bill's lines against its total.
- **Power BI template (.pbit)** for a one-click start.
- Optional Filipino / Taglish headlines.

## Limitations

- The forecast covers energy charges only and assumes last year's seasonal pattern; the "price keeps rising" line assumes last year's pace continues.
- Appliance figures are estimates from watts and hours, not measurements.
- Payment dates are Meralco's posting dates.

## License

MIT, see [LICENSE](LICENSE).
