# Changelog

## 2026-12-07

- Receipt Capture is now **Receipt & Check Capture** (folder `skills/receipt-check-capture`): snap a check to record payee, memo and check number before it clears, with a `Check #1042 · Payee` description, the memo in Note, digits in the optional Check Number column, and redacted check images (account number and signature) shown before upload.
- Good Morning, Money flags checks still uncashed after 30 days.
- Good Morning, Money, Category Health Check and Receipt Capture now read the Context tab when it's present (via the Google Sheets connector): tone, people, account roles, known payments and one-offs. The chat beats the tab, the tab beats defaults, and it can only make a skill stricter.

## 2026-12-04

- AI Context Interview: interview that fills in the Context tab, suggesting answers from your transactions.

## 2026-11-21

- Receipt Capture: file receipt photos into Tiller with a Drive-stored image, a 🧾 Receipt link, and placeholder rows that merge when the charge posts.

## 2026-11-18

- Good Morning, Money: daily brief with summary-first format, balances, connection checks, optional Resend email and Discuss button.
- Category Health Check: read-only category review with spot-audit evidence.
