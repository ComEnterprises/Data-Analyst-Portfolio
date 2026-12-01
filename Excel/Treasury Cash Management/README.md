# Treasury Cash Management & Reconciliation Analysis

An Excel-based treasury analysis project built with **synthetic financial data** to demonstrate cash positioning, bank-to-ledger reconciliation, short-term cash forecasting, scenario analysis, and liquidity monitoring.

> **Data notice:** All transactions, account balances, counterparties, and forecast assumptions in this workbook are simulated. They do not represent actual company or customer financial information.

## Project overview

This project models a simplified treasury workflow across three cash accounts. It combines transaction-level bank and ledger data with historical cash analysis and a 14-day forecast to illustrate how treasury analysts can monitor liquidity and investigate reconciliation exceptions.

## Workbook contents

| Worksheet | Purpose |
|---|---|
| `Transactions` | Synthetic bank and ledger transaction records, opening account balances, and forecast assumptions. |
| `Reconciliation` | Matches bank and ledger records by transaction reference and summarizes missing records, amount differences, and date differences. |
| `Cash Analysis` | Calculates daily historical cash inflows, outflows, net cash flow, and ending cash. |
| `Cash Forecast` | Projects a 14-day cash position and compares base, conservative, and optimistic scenarios. |
| `Dashboard` | Consolidates key cash, reconciliation, account-position, and liquidity indicators with supporting charts. |

## Key dashboard metrics

- **Ending historical cash:** $457,255
- **Base-case forecast ending cash:** $408,255
- **Reconciliation match rate:** 92.16%
- **Total reconciliation exceptions:** 12
- **Conservative scenario ending cash:** $320,855
- **Conservative liquidity cushion:** $70,855 above the modeled $250,000 minimum cash threshold

## Reconciliation methodology

Transactions are compared using their reference identifiers. The model identifies:

- Records present in the bank data but absent from the ledger
- Records present in the ledger data but absent from the bank data
- Amount mismatches
- Date mismatches

An exception is a flag for investigation, not proof of an error. Date differences may reflect timing or settlement, and amount differences require review before any adjustment is considered.

## Forecast and scenario analysis

The 14-day forecast uses explicit assumptions for receipts, supplier payments, payroll, other operating payments, and debt service. It compares:

- **Base case:** Forecast assumptions as entered
- **Conservative case:** Receipts reduced by 15% and payments increased by 10%
- **Optimistic case:** Receipts increased by 10% and payments reduced by 5%

The model assumes cash flows occur evenly across the forecast horizon. A production treasury forecast would ordinarily use dated expected receipts and disbursements, refreshed with current bank balances and business inputs.

## Tools and techniques

- Microsoft Excel
- Formula-driven cash flow analysis (`SUMIFS`, conditional logic, linked worksheet calculations)
- Transaction matching and exception categorization
- Daily cash roll-forward
- Scenario and sensitivity analysis
- Dashboard KPIs and charts

## Important modeling notes

- The workbook uses simulated data and illustrative assumptions.
- Internal transfers are represented as paired account movements. They should not be double-counted as external company-level cash flows.
- The $250,000 minimum cash threshold and liquidity-status bands are illustrative model assumptions, not universal treasury policy.
- The reconciliation match rate measures records matched under the model's matching logic; it does not independently establish the accuracy of source systems.

## Files

- `Cash_Management_&_Reconciliation_Analysis.xlsx` — Excel workbook containing the model and dashboard.

## How to review

Open the workbook in Microsoft Excel. Start with the `Dashboard` sheet for the summary, then review `Reconciliation`, `Cash Analysis`, and `Cash Forecast` for supporting calculations. The `Transactions` sheet contains the synthetic source data and assumptions.
