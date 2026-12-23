# CSADPRG MCO2: Banking System with Reports (C, Procedural)

An extension of the MCO1 banking system. Besides the multi-currency accounts and transactions, it validates the input data and generates analysis reports as CSV and JSON.

By Bobadilla, Calvez, Casao and Sanico.

## Outputs

| File | Contents |
| --- | --- |
| `report1_banking_privilege_tiers.csv` | Client privilege tiers |
| `report2_interest_expense_projection.csv` | Interest expense projection |
| `report3_suspicious_client_behavior.csv` | Flagged suspicious activity |
| `report4_monthly_cash_flow_summary.csv` | Monthly cash flow |
| `summary.json` | Summary of all reports |
| `validation_log.txt` | Records that failed validation |

## Build and run

```powershell
gcc -std=c99 -o bank.exe MCO2_10_C.c
.\bank.exe
```

Input data: `accounts.txt`, `rates.txt`, `transactions.txt` and `ORIG.csv`.
