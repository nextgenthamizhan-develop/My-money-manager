# FinManager Cloud

Personal Finance, Budget & Active Loan Portfolio Tracker — a single-file cloud web app.

## Features
- Income and expense ledger with month-wise views
- Active loans / EMI tracking with balances
- Statement export (PDF / CSV)
- Firebase Authentication and Firestore cloud sync
- Installable on mobile (PWA)

## Live app
https://nextgenthamizhan-develop.github.io/My-money-manager/

Data is stored per signed-in user in Firestore under `users/{uid}/personal_finance_records` and `users/{uid}/active_loans`.
