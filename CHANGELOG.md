# Changelog

## 2026-12-30

- New skill: **Unusual Activity** flags new transactions worth a look. A rules-based pass scores each one against the user's own history (medians and MAD; merchants, recurring series by amount band, places, daily baselines) with reason codes: `CARD_TEST`, `DUPLICATE`, `RECURRING_DOUBLE`, `RECURRING_DRIFT_UP`, `TRIAL_CONVERTED`, `NEW_MERCHANT_ODD_AMOUNT`, `GEO_NEW`, `VELOCITY`, `NEW_P2P_PAYEE`, `NEW_MONEY_IN`. The AI reviews only candidates, dismisses false positives and explains the rest. "This was me" / "not me" feedback is stored as Tags (`unusual:ok`, `unusual:not-me`, plus reason codes) for a per-detector scorecard. Written as a prototype of a possible backend service.
- Good Morning, Money no longer has its own fraud rules: 🚨 Check these comes from Unusual Activity (installed, or read from GitHub), with price increases and trials turning paid in 🔁 Subscriptions.

## 2026-12-10

- New skill: **Match & Reconcile** merges `match:` placeholder rows with the bank transactions they stand for. Hard gates (same account, exact amount, posted only, a 2-day-before to 10-day-after window for receipts and 1 day before to 45 days after for checks, no conflicting check number), unique both ways, Sure/Maybe/Stale tiers with near misses, and a preview. The bank row is kept; the placeholder's details move onto it before the placeholder is deleted. Runs daily as a scheduled task in report-only mode, or auto-merges Sure pairs if you opt in after a warning.
- Receipt & Check Capture: points to Match & Reconcile for merging instead of an attach-later fallback; asks "Was there a tip? If so, what was the final charge?" instead of matching a tip range; skips pending rows when looking for the posted charge; never matches a check with a different check number; check window is now 45 days.
- Good Morning, Money: "🧾 Waiting to match" replaces "Uncashed checks", adding placeholders that look ready to merge and receipts that never matched.
- Receipt & Check Capture: a first-run setup creates the Tiller Receipts folder (with your OK) and suggests the Receipt and Source columns; placeholder rows go where their date belongs and copy their neighbors' formatting, so Date Added follows the column's format.

## 2026-12-09

- One-line install prompts now say "exactly as written" and remind you to check the save card, since some AI tools summarize web pages instead of copying them.
- The Context template now includes Tiller's guide for AI at the bottom of the tab. AI Context Interview finds the header by its `Key` label, never edits the guide, and puts new rows in the owner's section; the other skills read the guide as background.
- Every skill README has a one-line install prompt for Claude.
- Every skill README has a "Remove it" section covering what stays behind (scheduled tasks, Drive images, the Context tab).
- Good Morning, Money reads Date Added in whatever format the sheet uses, and falls back to transaction dates if it can't.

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
